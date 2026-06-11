# Research: sources/bpf-next/arch/s390/include/asm/hiperdispatch.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/hiperdispatch.h`
Declaration-only surface for hiperdispatch control: reset state, add a core, enable/disable. It likely fronts scheduler or topology code but this header exposes only lifecycle hooks. Study notes: no visible state layout here, so integration questions must be answered in implementation files.
