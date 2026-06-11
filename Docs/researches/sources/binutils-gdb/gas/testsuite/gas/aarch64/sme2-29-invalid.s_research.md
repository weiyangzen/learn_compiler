# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-29-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-29-invalid.s`
Negative tests for unpack operations `sunpk` and `uunpk`, covering wrong destination/source widths, malformed pair/quad destination groups, misaligned tuples, and invalid tuple-to-tuple width progressions. It shows both single-source-vector and grouped-source forms being rejected when width progression is wrong. Good study file for unpack typing rules.
