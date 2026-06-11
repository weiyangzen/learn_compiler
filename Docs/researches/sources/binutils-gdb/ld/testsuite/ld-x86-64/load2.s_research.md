# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/load2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/load2.s`
Purpose: same operand mix as `lea1.s`, likely paired with `load2.map` to test visibility-filtered relaxation. Depends on `my_section`, `foo`, common `bar`, and linker-generated boundary symbols. Study note: compare against `lea1.s` to isolate map-script effects.
