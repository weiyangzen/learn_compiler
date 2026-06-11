# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_extended_hypercalls.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_extended_hypercalls.c`
Simple positive-path test for Hyper-V extended hypercalls. Guest enables Hyper-V, sets hypercall page, invokes `HV_EXT_CALL_QUERY_CAPABILITIES`, host intercepts `KVM_EXIT_HYPERV`, writes a synthetic capability value to the provided output GPA, sets `HV_STATUS_SUCCESS`, and guest confirms the returned `u64`. Depends on Hyper-V CPUID feature `HV_ENABLE_EXTENDED_HYPERCALLS` and KVM’s Hyper-V exit path. Risk is intentionally narrow scope; negative coverage is delegated to `hyperv_features.c`.
