# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fmemLRbug.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fmemLRbug.s`
Procedure-shaped regression test for left/right floating subregister naming (`%fr6R/%fr6L/%fr6`) across short, indexed, and segmented memory forms, wrapped in `.proc/.callinfo/.entry` and returning via `bv %r0(%r2)`. Its role is focused bug coverage for assembler handling of LR aliases in both loads and stores; risk is that it is tightly bug-driven and not broad FPU memory coverage.
