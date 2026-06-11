# Research: sources/binutils-gdb/bfd/cpu-z8k.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-z8k.c`
- Purpose: defines Z8001 and Z8002 as separate Z8K machine descriptors.
- Important symbols/deps: custom `compatible()` requires same `arch` and same `mach`; `bfd_z8k_arch` is default `z8001` and chains to `z8002`.
- Integration/risk/study: unlike Z80, no family promotion exists here; mixed segmented/non-segmented variants remain incompatible by construction.
