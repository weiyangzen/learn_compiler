# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/arch-ss-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/arch-ss-2.c` is a negative `riscv` regression test. It deliberately constructs an unsupported combination so GCC must emit the expected diagnostic while preserving validation around RISC-V `-march` parsing, extension gating, and function/statement attribute handling.

## Important APIs/data structures
Defined functions: foo.

## Control flow
There is no intended runtime path. GCC reaches the marked invalid construct during parsing or lowering, and the expected error or warning text becomes the success condition.

## Dependencies
Primary compiler flags: -march=rv32gc_ssnpm_smnpm_smmpm_sspm_supm -mabi=ilp32d.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success.

## Risks
Diagnostic checks are coupled to exact wording and to where GCC chooses to report the issue, which makes them sensitive to message cleanup.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv32gc_ssnpm_smnpm_smmpm_sspm_supm -mabi=ilp32d. Expected diagnostics: '-march=rv32.\*ssnpm.*': ssnpm extension supports in rv64 only, '-march=rv32.\*smnpm.*': smnpm extension supports in rv64 only, '-march=rv32.\*smmpm.*': smmpm extension supports in rv64 only, '-march=rv32.\*sspm.*': sspm extension supports in rv64 only, and 1 more.
