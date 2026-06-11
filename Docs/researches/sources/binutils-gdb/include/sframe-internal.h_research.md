# Research: sources/binutils-gdb/include/sframe-internal.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sframe-internal.h`
- Purpose: tiny internal coordination header between GNU `as` and `ld` for SFrame.
- Important symbols: `SFRAME_V2_GNU_AS_LD_ENCODING_FLAGS`, currently requiring `SFRAME_F_FDE_FUNC_START_PCREL`.
- Dependencies: includes `sframe.h`.
- Integration role: encodes the subset of SFrame flags that must match across object producers/consumers during link-time merging.
- Risks/study notes: only one flag is mandated here, so future format evolution likely needs coordinated updates; this is policy, not raw format.
