# Research: sources/binutils-gdb/gold/testsuite/i386_mov_to_lea3.s

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/i386_mov_to_lea3.s`
Purpose: tests GOT access to `_DYNAMIC`, a linker-known symbol. Only `bar` is defined, containing `movl _DYNAMIC@GOT(%ecx), %eax`; integration is to exercise special-case relaxation. Study note: this isolates linker-generated symbol handling from ordinary user symbols.
