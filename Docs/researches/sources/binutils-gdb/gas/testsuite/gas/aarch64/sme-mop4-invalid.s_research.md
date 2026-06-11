# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4-invalid.s`
Negative coverage for `mop4` forms: wrong accumulator element sizes (`za0.s` where `.d`/expected shape differs), wrong source element widths, and illegal register/tile tuple selections. It mixes `bfmop4a`, `fmop4a`, `smop4a`, and `umop4a` so the assembler must reject both mnemonic-specific typing errors and tuple alignment/range violations. Integration role is error-path validation for operand checking; risk to watch is overlap with positive cases that could mask a too-permissive parser.
