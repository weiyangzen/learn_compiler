# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/hypercalls.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/hypercalls.c`
- Purpose: validates arm64 pseudo-firmware bitmap register interface and exposure/masking of related SMCCC hypercalls.
- Important symbols/config: firmware register metadata in `fw_reg_info[]`, stage machine `enum test_stage`, hypercall tables `hvc_info[]` / `false_hvc_info[]`, `steal_time_init()`, `test_fw_regs_before_vm_start()`, `test_fw_regs_after_vm_start()`.
- Dependencies/integration: uses `KVM_REG_ARM_*_BMAP` fw registers, SMCCC helpers, and KVM private time configuration via `KVM_ARM_VCPU_PVTIME_CTRL`.
- Integration role: checks fw bitmap register reset values and mutability before first run, verifies they become `EBUSY` after run, and then validates guest-visible hypercall support across disabled/enabled/false-query stages.
- Risks: behavior is tied to KVM ABI for feature register writability and SMCCC filtering; stage progression deliberately recreates the VM mid-test.
- Study notes: `test_guest_stage()` is the state machine pivot; `guest_test_hvc()` encodes the expected “supported vs `SMCCC_RET_NOT_SUPPORTED`” contract.
