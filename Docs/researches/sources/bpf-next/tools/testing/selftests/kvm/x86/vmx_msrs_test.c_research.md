# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_msrs_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/vmx_msrs_test.c`
Purpose: tests save/restore and mutability rules for VMX-related MSRs and `IA32_FEATURE_CONTROL`. Important symbols: `vmx_fixed{0,1,0and1}_msr_test()`, `vmx_save_restore_msrs_test()`, `ia32_feature_control_msr_test()`, and `__ia32_feature_control_msr_test()` which couples CPUID exposure to feature-control bits. Dependencies/integration: VMX host capability requirement, direct host-side `vcpu_{get,set}_msr()`, and CPUID feature mutation helpers. Risks/study notes: despite some assertion messages implying failures, the code expects KVM to sanitize or accept many writes; the study value is in which bits are treated as fixed, fungible, or feature-gated by guest CPUID.
