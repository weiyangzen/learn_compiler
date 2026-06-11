# Research: sources/bpf-next/drivers/gpio/gpio-mxc.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mxc.c`
- Purpose: i.MX GPIO driver covering multiple hardware generations, with generic-chip GPIO access, chained parent IRQs, runtime PM, and some suspend wakeup integration.
- Important symbols/configuration: per-generation `mxc_gpio_hwdata`; legacy 32-line-per-port assumption; both-edge support is native on newer hardware (`EDGE_SEL`) or emulated by flipping high/low trigger state; optional SCU wake configuration on i.MX8.
- Dependencies/integration: OF-only platform driver; generic IRQ chip over a legacy IRQ domain; MX2 uses one shared parent interrupt across all ports via a global list, while MX3-class parts use one parent IRQ per port.
- Risks/study notes: emulated both-edge mode on hardware without `EDGE_SEL` is not true dual-edge and instead alternates level-trigger polarity; runtime suspend disables the chained handler and optionally loses register state on power-off-capable SoCs, so save/restore paths matter.
