# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_tsc_scaling_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_tsc_scaling_test.c`
Measures observed TSC frequencies for scaled L1 and L2 guests: host scales L1 down via `KVM_SET_TSC_KHZ`, and L1 scales L2 up via VMX `TSC_MULTIPLIER` or SVM `MSR_AMD64_TSC_RATIO`. Guest stages sleep for about a second and report measured deltas; host compares against expected frequencies with 1% tolerance. Depends on TSC-based host clocksource, `KVM_CAP_TSC_CONTROL`, and nested scaling support. Risks are timing noise and the crude sleep-based estimator, but the tolerances are intentionally loose.
