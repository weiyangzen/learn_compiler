# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4-invalid.s`
Negative test for SME2/SVE2.1-style `ld1h` tuple loads. It probes bad tuple shapes, wrong predicate class (`p8`, `/m`, missing `/z`), forbidden registers (`xzr`, `sp,sp`), wrong shift amounts, and invalid strided tuple patterns like `{ z0.h, z3.h }`; this guards assembler operand validation for halfword tuple loads. Study note: the invalid cases show the exact contract for register-offset addressing: 64-bit GPRs only and `lsl #1` only.
