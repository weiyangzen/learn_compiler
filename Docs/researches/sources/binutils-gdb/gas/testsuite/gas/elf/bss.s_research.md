# Research: sources/binutils-gdb/gas/testsuite/gas/elf/bss.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/bss.s`
Purpose: broad `.bss`/NOBITS behavior test via macro `bss`, covering directives that should or should not be allowed in BSS-like sections, alignment, strings, LEB128s, fills, and dot-relative values. It repeats the macro in plain `.bss`, custom writable sections, a `%nobits` private section, and `.struct`. Risk/study: this is a policy/section-semantic test more than an opcode one.
