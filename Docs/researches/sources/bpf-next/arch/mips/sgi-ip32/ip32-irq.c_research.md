# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-irq.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-irq.c`
- Purpose: full interrupt-controller glue for IP32, covering CRIME, MACE PCI, MACE ISA, and CPU interrupt dispatch.
- Key symbols: `crime_mask`, `macepci_mask`, `maceisa_mask`, multiple irq_chip instances, `ip32_irq0()`…`ip32_irq5()`, `plat_irq_dispatch()`, `arch_init_irq()`.
- Dependencies/integration: CRIME interrupt bit layout is the top-level demux; MACE ISA/PIC-style subinterrupts are further decoded from `mace->perif.ctrl.istat`. Error IRQs are bound to the handlers from `crime.c`.
- Risks/study notes: most dispatch paths service one source per trap using `__ffs()`. Unknown CPU interrupt lines fall into `ip32_unknown_interrupt()` and then spin forever after dumping state.
