# Research: sources/gcc/gcc/testsuite/gcc.target/i386/crc-builtin-crc32.c

## Purpose
This file validates CRC32 builtin or intrinsic support on x86. It exists to keep instruction selection and interface behavior stable for the tested operand shape.

## Important APIs/Data Structures
- Functions defined: `rev_crc32_data8`, `rev_crc32_data16`, `rev_crc32_data32`
- Builtins/intrinsics touched: `__builtin_rev_crc32_data8`, `__builtin_rev_crc32_data16`, `__builtin_rev_crc32_data32`
- Included files: `stdint-gcc.h`

## Control Flow
The translation unit defines multiple small helpers `rev_crc32_data8`, `rev_crc32_data16`, `rev_crc32_data32`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `stdint-gcc.h`
- Compiler options: `-O2 -mcrc32`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_rev_crc32_data8`, `__builtin_rev_crc32_data16`, `__builtin_rev_crc32_data32`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mcrc32`
- Final checks: `/* { dg-final { scan-assembler-times "\tcrc32" 3 } } */`
