# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-base-64.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-base-64.s`
64-bit baseline symbol corpus spanning default, `.data`, and custom `__HERE,__there` sections, with local labels, globals, undefined references via `.quad _name`, `.comm`, and `.lcomm`. Its role is to seed predictable symbol-table content for higher-level tests like `symbols-6-64.s`. Study note: compare with `symbols-base.s` to isolate 64-bit width changes.
