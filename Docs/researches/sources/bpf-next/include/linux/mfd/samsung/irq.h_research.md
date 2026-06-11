# Research: sources/bpf-next/include/linux/mfd/samsung/irq.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/irq.h`
Central interrupt numbering/mask header for many Samsung PMIC families (`S2MPA01`, `S2MPG10/11`, `S2MPS11/14`, `S2MPU02/05`, `S5M8767`). It encodes per-chip IRQ enums in register order and colocates raw mask macros beside them, which is useful for regmap-irq tables and status decoding. The obvious risk is namespace size and heterogeneity: similar event names do not imply identical bit positions or register groupings across chips.
