# Research: sources/elfutils/tests/low_high_pc.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/low_high_pc.c`
Purpose: validates `dwarf_lowpc`/`dwarf_highpc` against DIE attributes across CUs, functions, and split skeleton subdies. Important symbols: `handle_die` checks presence-vs-decoder consistency and enforces `highpc > lowpc` except an old GCC compile-unit edge case; `fail` prints file/offset/name context and exits. Dependencies: Dwfl CU iteration, `dwarf_getfuncs`, `dwarf_cu_info`, DWARF unit-type constants. Integration role: regression coverage for low/high PC decoding, including DWARF5 skeleton-unit traversal. Risks/study notes: global `args` state is non-reentrant; exits on first violation; directly dereferences `a.cu->cu` internals via `dwarf_cu_info`.
