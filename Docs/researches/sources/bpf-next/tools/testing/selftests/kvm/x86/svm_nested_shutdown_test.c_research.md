# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_shutdown_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_shutdown_test.c`
Purpose: validates that an unintercepted shutdown in L2 does not crash the host and results in a clean shutdown exit. Important symbols: `l2_guest_code()` executes `ud2`, `l1_guest_code()` disables `INTERCEPT_SHUTDOWN` and corrupts IDT entries to force the shutdown chain, and `main()` expects `KVM_EXIT_SHUTDOWN`. Dependencies/integration: SVM nested helpers plus direct mutation of the guest IDT provided by the selftest VM. Risks/study notes: this is deliberately constructing nested exception escalation (`#UD` -> `#NP` -> `#DF` -> shutdown), so it is primarily a robustness test for exceptional nested-exit handling.
