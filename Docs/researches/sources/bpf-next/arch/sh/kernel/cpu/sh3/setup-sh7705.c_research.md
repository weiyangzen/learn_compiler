# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7705.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh7705.c`
- SH7705 platform setup combining local INTC vectors/priorities with platform devices for SCIF0/1, TMU, and RTC. It delegates external IRQ handling to shared SH3 code via `plat_irq_setup_sh3()`.
- Important integration details: SCIF ports use `sh770x_sci_port_ops` and `SCIx_SH7705_SCIF_REGTYPE`; RTC gets `RTC_CAP_4_DIGIT_YEAR`. Hard-coded `evt2irq()` mappings and split serial numbering (`scif0_device` uses event `0x900`) are the main things to track.
