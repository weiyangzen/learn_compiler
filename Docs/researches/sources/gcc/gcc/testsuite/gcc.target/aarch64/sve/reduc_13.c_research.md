# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/reduc_13.c

## Purpose
- This file is a GCC `testsuite source file` under `gcc.target/aarch64/sve`, spanning 101 source line(s). It primarily targets reduction recognition and SVE horizontal lowering.
- Its main contract is compile-time or assembly-time: if the compiler stops producing the expected pattern, the testsuite should fail even before any program is run.

## Important APIs/Data Structures
- Named functions: `__attribute__`.
- Core scalar/vector types mentioned: `int`.

## Control Flow
- Visible entry points: __attribute__.
- Syntactic control-flow markers in the source: 6 `for` loop(s).
- Key helper/intrinsic calls appearing in expressions include add_loop, min_loop, max_loop, and_loop, or_loop, eor_loop.

## Dependencies
- The main external dependency is the GCC testsuite harness plus the specific AArch64/SVE backend mode implied by this testsuite source file.

## Integration Points
- Integrates with DejaGnu through `dg-*` directives that decide whether the file is compiled, assembled, or executed and what postconditions are checked.
- Hooks directly into backend verification by matching final assembler or dump output, making it a regression guard for specific lowering patterns.

## Risks
- Exact assembler/body matching is brittle: harmless scheduling, register allocation, or mnemonic selection changes can break the test without a user-visible regression.

## Test/Build Signals
- File role: testsuite source file.
- Primary options: `-O3 -msve-vector-bits=256 --param vect-partial-vector-usage=1`.
- Post-build checks present: `/* { dg-final { scan-assembler-times {\tadd\tz[0-9]+\.s, z[0-9]+\.s, z[0-9]+\.s\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tadd\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 1 } } */`; `/* { dg-final { scan-assembler-times {\tumin\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */`; `/* { dg-final { scan-assembler-times {\tumax\tz[0-9]+\.s, p[0-7]/m, z[0-9]+\.s, z[0-9]+\.s\n} 2 } } */` ...
