# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-4-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-4-invalid.s`
Negative test for `svdot`/`uvdot`-style variants, rejecting illegal pair forms, bad lane indices, wrong tuple starts, and unsupported whole-vector or tuple-tuple forms. This keeps the specialized dot-product subset from inheriting acceptance rules from the more general `sdot`/`udot` parser. Study note: the first line is important because it shows `svdot` is quad-only in this test surface.
