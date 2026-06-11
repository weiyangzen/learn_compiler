# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6.s`
Positive SME2 test for `cntp`, `pext`, `ptrue`, and tuple `sel`. It validates element-size variants, grouped predicate extraction, and `sel` on pair and quad vector tuples under tuple predicates `pn8..pn15`; this broadens the SVE2.1 predicate tests with SME2 tuple data selection semantics. Risk/study: the `sel` cases encode strict coupling between predicate width and tuple layout, so they are good references for register-group legality.
