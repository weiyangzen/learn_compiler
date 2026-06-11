# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/svm_int_ctl_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/svm_int_ctl_test.c`
Purpose: nested-SVM test for simultaneous delivery of real interrupts and virtual interrupts (`V_IRQ`) to L2. Important symbols: `VINTR_IRQ_NUMBER`, `INTR_IRQ_NUMBER`, guest handlers toggling `vintr_irq_called` / `intr_irq_called`, and `l1_guest_code()` programming `vmcb->control.int_ctl` / `int_vector`. Dependencies/integration: SVM-only, depends on LAPIC/x2APIC helpers and `generic_svm_setup()`. Risks/study notes: the test specifically disables virtual interrupt masking and interrupt intercepts so delivery lands in L2; failure usually indicates incorrect routing between L0/L1/L2 interrupt machinery.
