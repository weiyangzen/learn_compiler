# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-7.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/symbols-7.s`
Edge-case indirect-symbol test in a non-lazy-symbol-pointer section using absolute expressions (`a = 5`, `b = 10`, `c = 20`), local labels like `L01`, and a global absolute symbol `c`. It checks that indirect symbols can reference symbols/expressions with varying definition styles while payloads use `.space` or `.long L01-.`. Study note: this is more about symbol classification than pointer semantics.
