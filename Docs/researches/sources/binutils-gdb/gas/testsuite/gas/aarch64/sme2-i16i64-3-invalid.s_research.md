# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-3-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-3-invalid.s`
Negative test for `.h`-based dot-product accumulation into `za.d`, mostly around `sdot` plus obviously unsupported `sudot` spellings/forms. It checks illegal lane indices and rejects non-existent signed/unsigned hybrid mnemonics in this encoding space. Study note: small file, but useful because it isolates lane-index legality from the broader tuple-shape checks handled elsewhere.
