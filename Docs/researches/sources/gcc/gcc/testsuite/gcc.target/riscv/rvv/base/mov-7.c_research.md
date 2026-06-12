# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-7.c

## Purpose
Small regression test for `REGMODE_NATURAL_SIZE` handling in the RISC-V backend. It mixes two RVV modes with the same LMUL but different element widths in one function to ensure both objects can be loaded and stored without mode-management problems.

## Important APIs and Data Structures
The file uses `vint8mf2_t` and `vint32mf2_t` from `riscv_vector.h` and contains a single function, `foo`. Unlike the regex-driven move files, this testcase is a pure compile check with no final assembler matcher.

## Control Flow
`foo` loads an 8-bit fractional-LMUL vector and a 32-bit fractional-LMUL vector from the same base pointer, then stores them to two output locations. The mixed-mode live range is the main control-flow feature rather than any loops or branches.

## Dependencies
Dependencies are RVV-enabled compilation with `-march=rv32gcv -mabi=ilp32d -O3` and the vector type declarations from `riscv_vector.h`.

## Integration Points
It integrates with backend mode-handling logic rather than a specific instruction regex. The file exists to catch ICEs, invalid mode assumptions, or bad spill/copy decisions when two natural-size interpretations coexist.

## Risks
Because there is no detailed post-pass matcher, failures here are likely to show up as compile errors or backend miscompilations rather than regex mismatches. The pointer arithmetic on `out + 16` also assumes the intended byte layout used by the test.

## Test/Build Signals
The signal is simply that the source compiles successfully at `-O3` for `rv32gcv`. There is no runtime execution or assembler scan.
