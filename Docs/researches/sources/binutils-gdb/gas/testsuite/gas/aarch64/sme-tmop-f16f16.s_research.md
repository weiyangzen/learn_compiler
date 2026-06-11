# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f16f16.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-f16f16.s`
Same structure as the BF16 file but for floating `ftmopa` with 16-bit sources and 16-bit accumulator lanes. It checks valid tuple boundaries, scalar source extremes, indexed lane operands, and legal ZA bank numbers. Integration role is positive encoder coverage for the pure-FP half-precision TMOP form; study note: compare directly against `sme-tmop-b16b16.s` to see mnemonic-only semantic shifts.
