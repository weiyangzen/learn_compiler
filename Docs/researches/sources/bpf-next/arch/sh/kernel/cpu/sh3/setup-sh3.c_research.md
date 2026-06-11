# Research: sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh3.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh3/setup-sh3.c`
- Shared SH-3 IRQ controller support for external `IRQ0-5`. It defines separate descriptors for `IRQ0-3` and `IRQ4-5`, plus priority, acknowledge, and sense registers.
- `plat_irq_setup_pins()` only supports `IRQ_MODE_IRQ` and programs `INTC_ICR1_IRQLVL`; `plat_irq_setup_sh3()` registers the second descriptor. Risk is limited feature support: other modes `BUG()` immediately.
