# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-bad-abstract-origin.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-bad-abstract-origin.c`
Purpose: source scaffold for tests involving invalid `DW_AT_abstract_origin` relationships, likely around inlining. `func_a` and `func_b` emit many sequential asm labels around increments of `global_var`, and comments mark semantic anchor points such as “inline func_a call line.”
Important symbols/configuration: `global_var`, `func_a_label`, `func_b_label`, `func_a_0..6`, `func_b_0..5`, `main_label`. Dependencies/integration: a companion generator can map bogus abstract-origin/inlined-subroutine metadata onto these exact PCs. Risks/study notes: label placement comments are strict; inserting code before markers would break companion DWARF synthesis.
