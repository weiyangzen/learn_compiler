# Research: sources/bpf-next/arch/powerpc/kernel/idle_64e.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/idle_64e.S`
Purpose: 64-bit Book3E idle assembly for native `wait` and ePAPR hypercall-based idle loops. Important symbols are the `BOOK3E_IDLE` macro instances `epapr_ev_idle` and `e500_idle`, plus patch point `epapr_ev_idle_start`; the code hard-disables IRQs, checks pending PACA flags, marks software IRQ state enabled for lockdep/accounting, sets `_TLF_NAPPING`, re-enables hard IRQs, and then sleeps in a loop. Integration is with PACA fields, trace IRQFLAGS, ePAPR hcall patching, and idle return via LR; risk is in the IRQ-state choreography and reliance on wakeup paths honoring `_TLF_NAPPING`.
