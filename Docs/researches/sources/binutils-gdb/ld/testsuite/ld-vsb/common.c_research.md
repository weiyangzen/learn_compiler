# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/common.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/common.c`
Visibility/shared-binding test for hidden global `foo`. It defines `foo`, marks it hidden via inline asm, and exposes `_start`/`__start` that return `foo`. Integration checks whether hidden data remains directly accessible and non-preemptible. Study note: tiny file, but inline `.hidden` is the key configuration.
