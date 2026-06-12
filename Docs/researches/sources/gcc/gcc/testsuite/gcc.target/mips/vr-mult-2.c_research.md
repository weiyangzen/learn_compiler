# Research: sources/gcc/gcc/testsuite/gcc.target/mips/vr-mult-2.c

## Purpose
Make sure that mul/addu is preferred over mtlo/macc and that mul/subu is preferred over mtlo/msac. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Representative backend artifacts include `mul .* mul`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-march=vr5500 -fpeephole2" }`. Execution coverage is gated by `{ dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } }`.

## Integration Points
The file plugs directly into the MIPS backend path for peephole/store-pair optimization. Success is judged through assembler-visible patterns such as `mul .* mul` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-march=vr5500 -fpeephole2" }. Guards: { dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } }. Final checks: `{ dg-final { scan-assembler "\tmul\t.*\tmul\t" } }`.
