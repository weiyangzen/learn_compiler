# Research: sources/bpf-next/arch/mips/jazz/irq.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/jazz/irq.c`
- Purpose: Jazz interrupt controller and timer initialization/dispatch.
- Important symbols: `r4030_lock`, `enable_r4030_irq`, `disable_r4030_irq`, `init_r4030_ints`, `arch_init_irq`, `plat_irq_dispatch`, `r4030_clockevent`, `plat_time_init`.
- Dependencies/integration: uses R4030/Jazz MMIO helpers, i8259 init, CPU IRQ init, wired TLB mappings, and Linux clockevents/request_irq APIs.
- Risks/study notes: dispatch relies on hardwired interrupt priority (`IRQ4` timer, `IRQ2` EISA, `IRQ1` local IO). `plat_time_init` hard-asserts `HZ == 100`.
