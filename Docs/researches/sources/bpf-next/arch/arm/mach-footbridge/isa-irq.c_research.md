# Research: sources/bpf-next/arch/arm/mach-footbridge/isa-irq.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/isa-irq.c`
- Purpose: legacy ISA PIC initialization and chained interrupt handling behind a FootBridge host IRQ.
- Important symbols: low/high PIC `irq_chip`s, `isa_irq_handler()`, `isa_init_irq(host_irq)`, PIC resource claims.
- Dependencies/integration/risk: depends on 8259-compatible PIC presence detection via programmed test pattern; host IRQ wiring differs per board, and NetWinder has a special no-auto-enable quirk for ISA IRQ11.
