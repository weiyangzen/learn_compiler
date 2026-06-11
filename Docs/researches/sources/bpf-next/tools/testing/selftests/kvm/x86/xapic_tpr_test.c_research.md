# Research: sources/bpf-next/tools/testing/selftests/kvm/x86/xapic_tpr_test.c

Source group: `group-004629-59af38d97cf1`
Grouped report: `Docs/researches/groups/group-004629-59af38d97cf1_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/x86/xapic_tpr_test.c`
Purpose: checks consistency of APIC TPR/PPR/CR8 semantics and interrupt masking thresholds in both xAPIC and x2APIC modes. Important symbols: shared atomic `tpr_guest_irq_sync_val`, mode-specific IRQ handlers, helpers to read guest TPR/PPR/CR8, and host routines that edit LAPIC task priority through `KVM_GET/SET_LAPIC`. Dependencies/integration: APIC helpers, optional x2APIC exposure via CPUID, and UCALL-based stage coordination. Risks/study notes: the test confirms both reset state and dynamic masking behavior; it is useful for understanding KVM’s coupling between LAPIC task priority and CR8 virtualization.
