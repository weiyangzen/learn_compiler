# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-9.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-9.s`
Positive test for integer/FP tuple accumulation into `za.s`, plus tuple-vector `add`/`sub` forms outside ZA. Key symbols are ZA slice selectors like `za.s[w8, 0, vgx2]`, pair/quad tuple groups, and destructive forms with scalar or tuple third operands; integration-wise this covers the SME2 ZA tile-accumulation parser/encoder. Risk/study: the valid wraparound tuple spellings such as `{ z31.s - z0.s }` are easy to miss but architecturally important.
