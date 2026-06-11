# Research: sources/binutils-gdb/gold/testsuite/i386_mov_to_lea1.s

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/i386_mov_to_lea1.s`
Purpose: baseline i386 case where global `foo` accessed via `foo@GOT(%ecx)` may be relaxable. Key symbols are global function `foo` and function `bar`; integration is one input assembly for the relaxation matrix. Study note: the section is purely text and relocation-driven.
