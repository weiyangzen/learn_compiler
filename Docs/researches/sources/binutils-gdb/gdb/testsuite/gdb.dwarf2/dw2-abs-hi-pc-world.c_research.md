# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-world.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-abs-hi-pc-world.c`
Purpose: code half of the `world` absolute-high-PC test. It increments `v` and emits labels mirrored by the debug-only assembly.
Important symbols/configuration: `world_label`, `.world0`, `.world1`. Dependencies/integration: coupled tightly to `dw2-abs-hi-pc-world-dbg.S`. Risks/study notes: same label-coupling fragility as the `hello` variant.
