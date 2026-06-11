# Research: sources/bpf-next/arch/mips/lantiq/irq.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/irq.c`
Purpose: interrupt-controller support for Lantiq ICU/EIU.

Important symbols/configuration: ICU register layout, optional EIU external IRQ block, `ltq_irq_type` / `ltq_eiu_type`, chained handler `ltq_hw_irq_handler()`, irqdomain mapping via `icu_of_init()`, and exported helpers `get_c0_perfcount_int()` / `get_c0_compare_int()`.

Dependencies/integration: depends on DT-compatible `lantiq,icu` and optional `lantiq,eiu-xway`; integrates with generic irqdomain/irqchip, MIPS CPU IRQ cascade, and EBU ack quirk handling.

Risks: silicon bug workaround assumes only highest set bit in `IOSR` is valid; affinity handling only updates software effective mask and real enabling picks the first CPU in that mask; optional EIU logic is XWAY-specific but lives in common file.

Study notes: pay attention to the distinction between MIPS CPU IRQ 2.. and internal ICU interrupt modules.
