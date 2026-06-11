# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-20-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-20-invalid.s`
Negative tests for `suvdot`, rejecting null operands, wrong widths, wrong target kinds, malformed tuple lengths, illegal `vgx` choice, bad tuple starts, and lane-index/register-range errors. It is the rejection counterpart to the byte-only mixed-sign vector-dot family. The narrow mnemonic scope makes it mainly a type/shape validator.
