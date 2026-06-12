# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-movs.c

## Purpose
This compile-only regression test checks that GCC lowers `sse2-movs.c` to the expected SSE2-oriented instruction sequence for the expressed operation. The source is intentionally small so backend instruction selection or optimization regressions are easy to detect from the emitted assembly.

## Important APIs/Data Structures
- Key functions: `movss`, `movsd`.
- Notable local/global data objects include `b`, `a`, which carry expected values, inputs, or dispatch tables for the check.
- DejaGnu final checks scan for `scan-assembler "movss"`, `scan-assembler "movsd"`, `scan-assembler-not "unpcklps"`, `scan-assembler-not "shufps"`, which acts as the externally visible success contract for code generation.

## Control Flow
There is no runtime execution path. GCC only needs to parse and optimize the declared globals and helper functions, after which DejaGnu inspects the generated output for `scan-assembler "movss"`, `scan-assembler "movsd"`, `scan-assembler-not "unpcklps"`, `scan-assembler-not "shufps"`.

## Dependencies
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.
- Execution/compilation is gated by effective-target requirements such as `sse2`.

## Integration Points
- Its final pass/fail state also depends on DejaGnu pattern scans, so it integrates with backend assembly/tree-dump expectations rather than only runtime comparisons.

## Risks
- Assembler or dump-pattern matching is intentionally strict, which makes the test sensitive to harmless mnemonic spelling, scheduling, or pattern-selection changes in the backend.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-O2 -msse2`.
- Target gates: `sse2`.
- Post-build checks: `scan-assembler "movss"`, `scan-assembler "movsd"`, `scan-assembler-not "unpcklps"`, `scan-assembler-not "shufps"`, `scan-assembler-not "shufpd"`.
