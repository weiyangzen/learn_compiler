# Research: sources/bpf-next/arch/mips/kvm/interrupt.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/interrupt.c`
- Purpose: simple interrupt delivery helpers for queued guest exceptions.
- Important symbols/config: `kvm_mips_deliver_interrupts()` walks `pending_exceptions_clr` then `pending_exceptions`; `kvm_mips_pending_timer()` tests `MIPS_EXC_INT_TIMER`.
- Dependencies/integration: fully delegated to `kvm_mips_callbacks->irq_clear()` / `irq_deliver()` and bit definitions from `interrupt.h`.
- Risks/study notes: ordering matters: clears happen before delivers. Bitfield semantics are owned elsewhere, so this file is a thin policy layer.
