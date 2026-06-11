# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5-sve2p1.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5-sve2p1.s`
Positive SVE2.1 acceptance test for tuple `ld1w`/`ldnt1w`/`st1w`/`stnt1w`. It covers pair and quad contiguous tuple groups, immediate `mul vl` addressing, and register-offset addressing with `lsl #2`; this is the feature-gated sibling of the broader SME2 test. Risk/study: there are no strided tuple loads/stores here, so the file mostly validates the common SVE2.1 parser surface.
