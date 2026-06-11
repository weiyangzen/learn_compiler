# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7206.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7206.c`
- Board/SoC setup for SH7206: defines the INTC vector/group/priority/mask tables, registers the controller in `plat_irq_setup()`, and instantiates platform devices for 4 SCIF ports, CMT, and MTU2S. Key symbols are `vectors[]`, `prio_registers[]`, `mask_registers[]`, `sh7206_devices[]`, and `plat_early_device_setup()`.
- Dependencies are the generic SH INTC framework, `sh-sci`, `sh-cmt-16`, and `sh-mtu2s` drivers. Early boot explicitly ungates CMT/MTU2 clocks via `STBCR3/4`; risk is that IRQ numbers and named timer IRQs are hard-coded SoC ABI, so any mismatch breaks driver binding or interrupt routing.
