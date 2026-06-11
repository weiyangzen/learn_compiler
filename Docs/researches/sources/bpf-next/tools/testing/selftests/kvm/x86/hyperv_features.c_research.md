# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_features.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/hyperv_features.c`
Large feature-gating matrix for Hyper-V MSRs and hypercalls under `KVM_CAP_HYPERV_ENFORCE_CPUID`. `guest_test_msrs_access()` rebuilds a VM for each stage, progressively enabling guest CPUID bits and checking whether reads/writes fault or succeed for many Hyper-V MSRs; `guest_test_hcalls_access()` does the same for hypercall controls and expected status codes or `#UD`. Dependencies include Hyper-V CPUID feature mutation helpers, CPUID enforcement capability, and persistent copying of previous CPUID state between stages. Risks are maintainability and long stage tables, but the file is valuable as executable documentation of CPUID-to-feature gating.
