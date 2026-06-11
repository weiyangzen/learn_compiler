# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/warn-1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/warn-1.s`
Warning-only Mach-O test for oversize alignment arguments in `.lcomm` and `.comm`, expecting clamp-to-15 diagnostics. The `dg-warning` directives are the important configuration. Study note: this verifies graceful degradation rather than hard failure.
