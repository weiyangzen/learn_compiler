# Research: sources/elfutils/tests/nvidia_extended_linemap_libdw.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/nvidia_extended_linemap_libdw.c`
Purpose: specialized `dwarf_next_lines` inspector for NVIDIA extended line maps and inline context chains. Important symbols: same per-line checks as `next-lines.c`, plus `dwarf_linecontext(lb, l)` walking and `dwarf_linefunctionname(dbg, callee_context)` printing nested inline call sites. Dependencies: `libdw` extended line-context APIs. Integration role: targets vendor-specific or extended inline-context metadata handling in libdw. Risks/study notes: assumes `dwarf_linecontext` can be walked repeatedly without extra guards, duplicates much of `next-lines.c`, and output is shaped for manual inspection rather than strict assertions.
