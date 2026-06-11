# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/irq-st.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/irq-st.h`
Purpose: STMicro syscfg interrupt-routing constants. Important symbols are source selectors like `ST_IRQ_SYSCFG_EXT_*`, `CTI_*`, `PMU_*`, `pl310_L2`, plus `ST_IRQ_SYSCFG_DISABLED` and inversion bitmasks `ST_IRQ_SYSCFG_EXT_*_INV`. No dependencies. Risks/study notes: `DISABLED` is an all-ones sentinel, not a normal IRQ ID, and the inversion flags are separate bitmasks rather than alternate source numbers.
