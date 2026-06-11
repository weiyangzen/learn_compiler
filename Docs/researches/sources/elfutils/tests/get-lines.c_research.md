# Research: sources/elfutils/tests/get-lines.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/get-lines.c`
Purpose: full line-table walker for each CU, with consistency checks between `Dwarf_Line` and `Dwarf_Files` views. Important symbols: `dwarf_getsrcfiles` is called first to assert lazy loading, `dwarf_getsrclines` loads lines, and each line prints address/file/line/column plus flags (`is_stmt`, `end_sequence`, `basic_block`, `prologue_end`, `epilogue_begin`). Dependencies: public `libdw` plus internal `libdwP.h` for `die.cu->lines`. Integration role: validates line decoding, file-index mapping via `dwarf_line_file`, and line-flag accessors. Risks/study notes: only reports first mismatch per CU, uses internal CU state, and relies on exact string equality for source paths.
