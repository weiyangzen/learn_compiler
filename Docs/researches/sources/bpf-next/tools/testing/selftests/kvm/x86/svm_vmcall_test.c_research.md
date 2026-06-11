# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_vmcall_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_vmcall_test.c`
Purpose: minimal nested-SVM test that `vmcall` in L2 exits to L1 as `SVM_EXIT_VMMCALL`. Important symbols: `l2_guest_code()` with raw `vmcall`, `l1_guest_code()` launching L2 and checking `vmcb->control.exit_code`, and a simple UCALL completion loop in `main()`. Dependencies/integration: SVM-only selftest helpers. Risks/study notes: very small but useful as a baseline nested-SVM bring-up/reference before more complicated exit-injection tests.
