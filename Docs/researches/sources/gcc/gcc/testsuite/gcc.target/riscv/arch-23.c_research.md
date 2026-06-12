# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/arch-23.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/arch-23.c` is a negative `riscv` regression test. It deliberately constructs an unsupported combination so GCC must emit the expected diagnostic while preserving validation around RISC-V `-march` parsing, extension gating, and function/statement attribute handling.

## Important APIs/data structures
Defined functions: foo.

## Control flow
There is no intended runtime path. GCC reaches the marked invalid construct during parsing or lowering, and the expected error or warning text becomes the success condition.

## Dependencies
Primary compiler flags: -march=rv64gvcw_zvl128_s123_x123 -mabi=lp64d.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success.

## Risks
Diagnostic checks are coupled to exact wording and to where GCC chooses to report the issue, which makes them sensitive to message cleanup.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gvcw_zvl128_s123_x123 -mabi=lp64d. Expected diagnostics: extension 'w' is unsupported standard single letter extension, extension 'zvl' starts with 'z' but is unsupported standard extension, extension 's123' starts with 's' but is unsupported standard supervisor extension, extension 'x123' starts with 'x' but is unsupported non-standard extension.
