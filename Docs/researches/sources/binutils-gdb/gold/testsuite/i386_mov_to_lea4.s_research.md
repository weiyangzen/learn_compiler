# Research: sources/binutils-gdb/gold/testsuite/i386_mov_to_lea4.s

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/i386_mov_to_lea4.s`
Purpose: hidden-symbol variant of the relaxation test. `foo` is `.hidden`, so `bar`’s GOT load should remain/non-remain according to test expectations; integration is visibility-sensitive relaxation coverage. Risk/study: `.hidden` changes preemptibility, which is exactly what the linker optimizer reasons about.
