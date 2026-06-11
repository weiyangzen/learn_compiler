# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsg.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsg.s`
Purpose: defines TLS object `a` and emits `a@dtpoff` relocations into custom debug-like section `.debug_foobar`. Integration role is ensuring TLS DTP-relative relocations are handled in nonstandard non-code sections. Study note: one 32-bit and one 64-bit form are present.
