# Research: sources/bpf-next/arch/mips/kvm/interrupt.h

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/interrupt.h`
- Purpose: shared interrupt/exception priority definitions for MIPS KVM.
- Important symbols/config: `MIPS_EXC_*` priority numbers, `MIPS_EXC_MAX`, `C_TI`, exported `kvm_priority_to_irq`, `kvm_irq_to_priority()`, `kvm_mips_pending_timer()`, `kvm_mips_deliver_interrupts()`.
- Dependencies/integration: used across exit handling, IRQ injection, timer detection, and Loongson IPI support.
- Risks/study notes: priorities are logical queueing order, not raw IRQ lines; mismatches with `kvm_priority_to_irq` tables in `mips.c` change guest-visible interrupt routing.
