# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-5-invalid.s`
Negative test for 32-bit tuple `ld1w` loads. It mirrors the `ld1h` invalid matrix with wrong tuple shapes, bad predicate namespace, illegal GPR forms, incorrect `lsl` value, and malformed strided tuples, ensuring operand diagnostics stay architecture-accurate. Study note: use it to infer the accepted tuple templates and that register-offset addressing is fixed to `lsl #2`.
