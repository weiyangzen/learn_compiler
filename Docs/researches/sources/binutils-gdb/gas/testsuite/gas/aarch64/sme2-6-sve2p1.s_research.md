# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6-sve2p1.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-6-sve2p1.s`
Positive SVE2.1 acceptance test for `cntp`, `pext`, and `ptrue`. Important symbols are tuple predicates `pn0..pn15`, lane indices like `pn8[3]`, and grouped predicate destinations such as `{ p0.b - p1.b }`; integration role is feature-gated validation of parser and encoder support for these predicate-manipulation instructions. Study note: only the SVE2.1-safe subset is present here; `sel` appears only in the SME2 file.
