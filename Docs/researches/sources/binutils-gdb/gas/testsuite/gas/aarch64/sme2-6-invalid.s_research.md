# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6-invalid.s`
Negative test for several SME2 control/data-movement instructions: `cntp`, `pext`, `ptrue`, and `sel`. It intentionally uses bad register classes, out-of-range `pn` indices, wrong element qualifiers, malformed tuple destinations, and illegal predicate slice indices to verify diagnostics across multiple parser paths. Study note: this file is especially useful for learning the split between normal predicates `pN` and tuple predicates `pnN`.
