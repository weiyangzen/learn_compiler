# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_clear_efer_svme.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_clear_efer_svme.c`
Purpose: checks that clearing `EFER.SVME` in L2 causes shutdown instead of allowing continued nested execution. Important symbols: `l2_guest_code()` reads/modifies `MSR_EFER`, `l1_guest_code()` launches L2, and `main()` expects `KVM_EXIT_SHUTDOWN`. Dependencies/integration: minimal SVM-only nested setup through `generic_svm_setup()` and `run_guest()`. Risks/study notes: both guest functions mark post-clear execution as unreachable, so this is a strict control-flow regression test around architectural invalid state.
