# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/arm-gic.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/arm-gic.h`
Purpose: canonical ARM GIC DT constants. Important symbols are cell-0 interrupt types (`GIC_SPI`, `GIC_PPI`, `GIC_ESPI`, `GIC_EPPI`) and cell-2 CPU mask helpers `GIC_CPU_MASK_RAW()`/`GIC_CPU_MASK_SIMPLE()`, with trigger flags imported from `<dt-bindings/interrupt-controller/irq.h>`. Integration is universal for GIC DT bindings. Risks/study notes: the mask helpers encode bits starting at bit 8, so callers must combine them with low-bit trigger flags rather than treat cell 2 as a single flat enum.
