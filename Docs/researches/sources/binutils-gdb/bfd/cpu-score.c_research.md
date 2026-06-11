# Research: sources/binutils-gdb/bfd/cpu-score.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-score.c`
- Purpose: defines Score architecture descriptors with `score7` as default and `score3` as alternate.
- Important symbols/deps: custom `compatible()` only accepts exact `arch` and `mach` matches; exports `bfd_score_arch` plus `arch_info_struct[0]`.
- Integration/risk/study: compatibility is stricter than many other CPU files, so mixed Score machine variants will never coalesce through BFD compatibility checks.
