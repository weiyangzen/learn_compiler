# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_soft_inject_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_nested_soft_inject_test.c`
Purpose: tests nested SVM software interrupt and NMI injection, especially return RIP handling and behavior across intervening nested page faults / IDT changes. Important symbols: `guest_bp_handler`, `guest_int_handler`, `guest_nmi_handler`, `l2_guest_code_int()`, `l2_guest_code_nmi()`, and `l1_guest_code()` programming `event_inj`, `next_rip`, intercepts, and alternate IDT base. Dependencies/integration: SVM nested helpers, APIC helpers for self-NMI, and host-side alarm timeout to catch hangs. Risks/study notes: the test is sensitive to nRIP-save support, exact `next_rip` semantics, and deferred delivery ordering around `VMMCALL`, `UD2`, and HLT exits.
