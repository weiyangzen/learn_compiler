# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/smccc_filter.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/smccc_filter.c`
Purpose: validates the SMCCC filter VM UAPI, both parameter validation and runtime behavior. Important symbols: `enum smccc_conduit`, `__set_smccc_filter()`, `setup_vm()`, constraint tests (`test_pad_must_be_zero()`, `test_filter_reserved_range()`, overlap/range/action tests), and behavior tests for `KVM_SMCCC_FILTER_DENY` vs `KVM_SMCCC_FILTER_FWD_TO_USER`. Dependencies/integration: uses PSCI/SMCCC kernel headers, KVM device attrs `KVM_ARM_VM_SMCCC_CTRL` / `KVM_ARM_VM_SMCCC_FILTER`, and guest-side `smccc_hvc()` / `smccc_smc()`. Risks/study notes: conduit coverage depends on whether the platform runs at EL2; reserved architecture SMCCC ranges are expected to fail with `EEXIST`; forwarded calls must exit as `KVM_EXIT_HYPERCALL` with correct SMC/HVC flagging.
