# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/state_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/state_test.c`
Purpose: broad save/restore test for general vCPU state, XSAVE state, and nested VMX/SVM state. Important symbols: `guest_code()` mutating multiple xfeatures, `svm_l1_guest_code()` / `vmx_l1_guest_code()`, `check_nested_state()`, and the host loop that saves state at every `UCALL_SYNC`, recreates the VM, restores, and validates register continuity. Dependencies/integration: uses nested helpers, xsave ioctls, CPUID mutation, and `KVM_CAP_NESTED_STATE`. Risks/study notes: this file is a dense reference for what KVM’s save/restore ABI is expected to preserve, including launched VMCS state, shadow VMCS state, SVM GIF/nRIP details, and XSAVE loading even without a populated guest CPUID.
