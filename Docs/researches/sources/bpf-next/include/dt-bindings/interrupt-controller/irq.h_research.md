# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/irq.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/irq.h`
Purpose: shared IRQ trigger-type ABI for DT bindings. It defines `IRQ_TYPE_NONE`, edge/level variants, and `IRQ_TYPE_EDGE_BOTH` as the OR of rising and falling. This file is the base dependency for multiple interrupt-controller headers. Risks/study notes: consumers rely on the bitmask structure here, so changing or reinterpreting these values would break broad binding compatibility.
