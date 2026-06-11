# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-2.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-2.s`
Negative weak-definition checks in a `coalesced` section: `a` and `b` are non-global, and `c` is undefined, so `.weak_definition` should fail for each per the embedded `dg-error`s. Dependency is Mach-O symbol class validation. Risk/study: distinguishes section eligibility from symbol visibility/definition status.
