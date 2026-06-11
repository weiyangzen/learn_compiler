# Research: sources/bpf-next/drivers/irqchip/irq-mxs.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mxs.c`
- Purpose: Freescale/NXP MXS and Alphascale ASM9260 ICOLL interrupt collector support.
- Important symbols: `struct icoll_priv`, bit/register helpers `icoll_intr_bitshift()/icoll_intr_reg()`, chip ops for MXS vs ASM9260, `icoll_handle_irq()`, `icoll_of_init()`, `asm9260_of_init()`.
- Dependencies/integration: top-level exception handler via `set_handle_irq()`, linear domain, OF-only. ASM9260 variant uses different register layout and explicit “clear” registers.
- Risks: file uses global singleton `icoll_priv` and `icoll_domain`; `icoll_handle_irq()` trusts hardware `stat` directly as hwirq and immediately acks vector register; MXS reset vs ASM9260 manual init paths differ significantly.
- Study notes: ICOLL is priority-aware, but this code effectively assumes only level 0 priority is used.
