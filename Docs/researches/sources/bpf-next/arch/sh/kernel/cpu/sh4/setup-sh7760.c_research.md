# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/setup-sh7760.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/setup-sh7760.c`
- SH7760 setup with a richer grouped interrupt controller and four serial-like devices (`SCIF0-2` plus SIM-as-SCI). `mask_registers[]` and `groups[]` are substantial because many sources are maskable in INTMSK registers.
- Platform devices expose four IRQ resources per SCIF port in driver order and a TMU block. Risk areas are the SIM port shim (`PORT_SCI` despite extra registers) and the custom `plat_irq_setup_pins()` IRLM handling.
