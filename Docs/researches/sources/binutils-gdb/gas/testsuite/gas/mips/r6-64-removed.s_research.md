# Research: sources/binutils-gdb/gas/testsuite/gas/mips/r6-64-removed.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/r6-64-removed.s`
Negative MIPS64r6-removal test: under `.set reorder`, it emits legacy 64-bit instructions like `daddi`, `dmult*`, `ddiv*`, `ldl/ldr/sdl/sdr` that r6 removed; this is strictly assembler-diagnostic coverage for ISA deprecations.
