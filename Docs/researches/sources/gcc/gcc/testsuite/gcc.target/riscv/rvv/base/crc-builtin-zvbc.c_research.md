# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/crc-builtin-zvbc.c

## Purpose
This compile test checks that the CRC builtins gated by `zvbc` are recognized on RVV targets and lowered to the carry-less multiply instruction sequence expected by the backend.

## Important APIs/data structures
Compiler builtins under test: `__builtin_crc8_data8`, `__builtin_crc16_data8`, `__builtin_crc16_data16`, `__builtin_crc32_data8`, `__builtin_crc32_data16`, `__builtin_crc32_data32`, `__builtin_rev_crc8_data8`, `__builtin_rev_crc16_data8`, and 4 more. Defined functions: `crc8_data8`, `crc16_data8`, `crc16_data16`, `crc32_data8`, `crc32_data16`, `crc32_data32`, `rev_crc8_data8`, `rev_crc16_data8`, `rev_crc16_data16`, `rev_crc32_data8`, and 2 more.

## Control flow
The file defines 12 top-level function(s): `crc8_data8`, `crc16_data8`, `crc16_data16`, `crc32_data8`, `crc32_data16`, `crc32_data32`, `rev_crc8_data8`, `rev_crc16_data8`, `rev_crc16_data16`, `rev_crc32_data8`, and 2 more. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `<stdint-gcc.h>`. Build options pin the target configuration to `-march=rv64gcv_zvbc -mabi=lp64d`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code.

## Risks
The file is small, but its directives encode exact expectations; backend cleanups can still invalidate those expectations if they change emitted text or diagnostics.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv_zvbc -mabi=lp64d`. Final checks: `scan-assembler-times "vclmul.vx" 12`, `scan-assembler-times "vclmulh.vx" 12`. Assembler/tree expectations mention `vclmul.vx`, `vclmulh.vx`.
