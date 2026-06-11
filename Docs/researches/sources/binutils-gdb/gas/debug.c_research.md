# Research: sources/binutils-gdb/gas/debug.c

Source group: `group-000208-d09d4e97c376`
Grouped report: `Docs/researches/groups/group-000208-d09d4e97c376_research.md`

## `sources/binutils-gdb/gas/debug.c`
- Purpose: debug-only dump helpers for assembler fragment chains and fragment contents.
- Important symbols: `dmp_frags`, `dmp_frag`, `var_chars`.
- Dependencies: `as.h`, `subsegs.h`, global assembler state such as `stdoutput`, `seg_info`, fragment/section types, and fragment enums like `rs_align`, `rs_fill`, `rs_org`, `rs_machine_dependent`.
- Integration role: developer diagnostics for internal frag layout; prints section/subsegment traversal and raw fragment metadata/literals.
- Risks: uses `%x` for pointer-like values (`fp`, `fr_symbol`, `fr_literal`), which is non-portable on wide-pointer hosts; only recognizes `SEG_DATA` and `SEG_TEXT`, so output for other sections is coarse.
- Study notes: useful for understanding how GAS lowers emitted code/data into frag chains before relaxation and writeout.
