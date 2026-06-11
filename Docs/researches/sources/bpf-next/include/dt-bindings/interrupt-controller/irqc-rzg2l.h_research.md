# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/irqc-rzg2l.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/irqc-rzg2l.h`
Purpose: Renesas RZ/G2L IRQC binding constants. It maps `RZG2L_NMI` to SPI0 and `RZG2L_IRQ0`..`RZG2L_IRQ7` to SPI1..SPI8. No includes. Risks/study notes: the constants are mapped-SPI indices, so treating them as raw IRQ input numbers without the documented offset will be wrong.
