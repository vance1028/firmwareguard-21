# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

worker-a 持有发布租约时，worker-b 发出 release 后得到成功，紧接着又取得同一租约，两个实例开始并行派发。当前不要修改目标仓库代码，请复现外部 owner 释放和再次获取的顺序，结合锁内状态定位所有权校验为何失效；生产代码与租约测试、配置在诊断中维持原状。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-21
- 仓库地址：https://github.com/vance1028/firmwareguard-21.git
- parent SHA：0f4c4597cd40e082c028cac2747eeb1b19179445

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-21.git bug-repro
cd bug-repro
git checkout --detach 0f4c4597cd40e082c028cac2747eeb1b19179445
go test ./internal/service -run ^TestWorkerLeaseRejectsForeignRelease$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestWorkerLeaseRejectsForeignRelease$ -count=1
--- FAIL: TestWorkerLeaseRejectsForeignRelease (0.00s)
    firmware_control_contract_test.go:282: worker-b released worker-a lease
FAIL
FAIL	firmware-rollout-control/internal/service	0.003s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestWorkerLeaseRejectsForeignRelease$ -count=1
--- FAIL: TestWorkerLeaseRejectsForeignRelease (0.00s)
    firmware_control_contract_test.go:282: worker-b released worker-a lease
FAIL
FAIL	firmware-rollout-control/internal/service	0.147s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

完成标准不是给出修复建议，而是结论必须说明触发条件、具体符号中的错误行为，以及它如何造成可观察异常。应从源码中的生命周期关系、运行时序和定向复现中定位具体 Go 文件和符号，说明错误动作如何一步步造成 TestWorkerLeaseRejectsForeignRelease 所揭示的异常；目标仓库代码、测试和配置零改动。
