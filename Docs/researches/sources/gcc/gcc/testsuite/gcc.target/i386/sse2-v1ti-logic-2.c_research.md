# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-v1ti-logic-2.c

## Purpose
This compile-only regression test checks that GCC lowers `sse2-v1ti-logic-2.c` to the expected SSE2-oriented instruction sequence for the expressed operation. The source is intentionally small so backend instruction selection or optimization regressions are easy to detect from the emitted assembly.

## Important APIs/Data Structures
- Key functions: `and2`, `and3`, `ior2`, `ior3`, `xor2`, `xor3`, `not1`, `not2`.
- Important target-facing types: `__int128`, `v1ti`.
- DejaGnu final checks scan for `scan-assembler-times "pand" 2`, `scan-assembler-times "por" 2`, `scan-assembler-times "pxor" 4`, which acts as the externally visible success contract for code generation.

## Control Flow
There is no runtime execution path. GCC only needs to parse and optimize the declared globals and helper functions, after which DejaGnu inspects the generated output for `scan-assembler-times "pand" 2`, `scan-assembler-times "por" 2`, `scan-assembler-times "pxor" 4`.

## Dependencies
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.

## Integration Points
- Its final pass/fail state also depends on DejaGnu pattern scans, so it integrates with backend assembly/tree-dump expectations rather than only runtime comparisons.

## Risks
- Assembler or dump-pattern matching is intentionally strict, which makes the test sensitive to harmless mnemonic spelling, scheduling, or pattern-selection changes in the backend.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-O2 -msse2`.
- Post-build checks: `scan-assembler-times "pand" 2`, `scan-assembler-times "por" 2`, `scan-assembler-times "pxor" 4`.
