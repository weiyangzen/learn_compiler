# Research: sources/bpf-next/include/dt-bindings/mfd/st,stpmic1.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/st,stpmic1.h`
Purpose: STPMIC1 PMIC DT constants for interrupt numbering and buck modes. Important symbols: `IT_*` IRQ indices and `STPMIC1_BUCK_MODE_NORMAL` / `...LP`. Dependencies/integration: used by ST PMIC driver bindings and irqdomain/regulator configuration. Risks/study notes: interrupt numbering is split into several contiguous semantic groups, but the header does not encode grouping structurally.
