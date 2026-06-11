# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/kvm_pv_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/kvm_pv_test.c`
Checks enforcement of KVM paravirtual feature CPUID gating: with `KVM_CAP_ENFORCE_PV_FEATURE_CPUID`, KVM PV MSRs should `#GP` and KVM hypercalls should return `-KVM_ENOSYS` when `KVM_CPUID_FEATURES` is cleared. `guest_main()` iterates static MSR and hypercall tables; host just prints progress ucalls and handles completion. `test_pv_unhalt()` separately validates `KVM_FEATURE_PV_UNHALT` interactions with `KVM_X86_DISABLE_EXITS_HLT`, immutability after vCPU creation, and behavior when the KVM CPUID signature is clobbered. Risk is partial coverage: PV_UNHALT is only checked for enumeration/ABI effects, not actual functional behavior.
