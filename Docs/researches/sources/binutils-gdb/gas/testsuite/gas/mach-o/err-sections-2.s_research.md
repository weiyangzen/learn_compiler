# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-sections-2.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-sections-2.s`
Companion negative test for shorthand directives `.symbol_stub`, `.lazy_symbol_pointer`, and `.non_lazy_symbol_pointer` on Darwin x86_64, where they should be rejected. Dependency is DejaGnu’s `dg-error` harness and target gating. Integration role is direct directive-level diagnostic coverage.
