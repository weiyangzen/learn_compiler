# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/nested_tsc_adjust_test.c

Source group: `group-004628-7bc8c2120e95`
Grouped report: `Docs/researches/groups/group-004628-7bc8c2120e95_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/nested_tsc_adjust_test.c`
Regression test for `MSR_IA32_TSC_ADJUST` propagation across nested guests when L2 writes `MSR_IA32_TSC` without interception and L1 uses TSC offsetting. L1 first writes TSC and checks adjust, then launches L2 with a TSC offset; L2 computes the underlying L1 TSC value, writes it minus `TSC_ADJUST_VALUE`, and both levels expect cumulative negative adjustments. Depends on nested SVM/VMX, TSC offsetting controls, and the architectural rule that WRMSR to TSC updates `TSC_ADJUST`. Study note: the unusual case is that the untrapped L2 write updates L1’s TSC state.
