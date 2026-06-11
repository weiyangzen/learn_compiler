# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-int.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-int.c`
- Purpose: interrupt-controller support for the INT2/INT3 ASICs used on Indy/Indigo2.
- Key symbols: `sgint`, local IRQ chips (`ip22_local0_irq_type` … `ip22_local3_irq_type`), dispatch helpers `indy_local0_irqdispatch()` / `indy_local1_irqdispatch()`, `plat_irq_dispatch()`, `arch_init_irq()`.
- Dependencies/integration: programs the various mask registers in `sgint`, builds 256-entry mask-to-IRQ lookup tables, installs CPU IRQ handling with `mips_cpu_irq_init()`, and optionally initializes EISA on FullHouse.
- Risks/study notes: dispatch only services one source per exception. The INT2 “fifo full” workaround is visible in `indy_local0_irqdispatch()`, which falls back to IRQ 0 when status latching fails.
