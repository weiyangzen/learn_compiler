# Research: sources/bpf-next/arch/nios2/include/asm/switch_to.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/switch_to.h`
Purpose: low-level task-switch macro wrapper around assembly `resume`. `switch_to(prev,next,last)` moves args into `r4/r5`, calls `resume`, and returns previous task in `last`; integration is scheduler context switching. Study note: clobber list and calling convention must stay aligned with `entry.S`.
