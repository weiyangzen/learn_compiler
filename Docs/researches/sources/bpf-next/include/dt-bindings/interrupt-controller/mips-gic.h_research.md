# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/mips-gic.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/mips-gic.h`
Purpose: MIPS GIC DT constants for shared vs local interrupt classes. It includes `<dt-bindings/interrupt-controller/irq.h>` for trigger semantics and adds `GIC_SHARED`/`GIC_LOCAL`. Integration is the MIPS interrupt specifier first-cell namespace. Risks/study notes: the `GIC_*` prefix overlaps conceptually with ARM GIC, but these meanings are different.
