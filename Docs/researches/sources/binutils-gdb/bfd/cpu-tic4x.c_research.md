# Research: sources/binutils-gdb/bfd/cpu-tic4x.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-tic4x.c`
- Purpose: defines TMS320C3x/C4x descriptors and a custom string scanner for permissive target-name parsing.
- Important symbols/deps: `tic4x_scan()` accepts prefixes like `ti`, `tms320`, optional `C/c`, then series digit `3` or `4`; exports `bfd_tic3x_arch` and `bfd_tic4x_arch`.
- Integration/risk/study: the file models DSP-style `32` bits per byte, which is easy to miss; the scan logic is intentionally loose and may accept odd spellings, so parser changes affect CLI target selection.
