# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-v1ti-shift.c

## Purpose
This run-mode semantic test uses 128-bit scalar and vector forms to verify that SSE2-backed lowering preserves wide integer behavior in `sse2-v1ti-shift.c`. The file compares many constant shift, rotate, move, or logic cases against scalar reference computations instead of trusting the vectorized form by itself.

## Important APIs/Data Structures
- Key functions: `ashl`, `lshr`, `rotr`, `ashl_1`, `ashl_2`, `ashl_7`, `ashl_8`, `ashl_9`.
- Important target-facing types: `__int128`, `v1ti`, `ti`.
- Notable local/global data objects include `table`, which carry expected values, inputs, or dispatch tables for the check.

## Control Flow
Runtime control flows through `ashl`, `lshr`, `rotr`, `ashl_1`, `ashl_2`. The test sets up aligned vectors, scalar references, or volatile globals, invokes the target operation, then compares the observed result against a scalar expectation with `abort`-style failure paths. A loop over prepared inputs or a dispatch table amplifies coverage.

## Dependencies
- Primary codegen flags come from `dg-options`: `-O2 -msse2`.
- Execution/compilation is gated by effective-target requirements such as `sse2`.

## Integration Points
- The main integration point is the DejaGnu testsuite driver, which compiles this file under the requested i386 target settings and interprets any local runtime failures or final directives.

## Risks
- The main risk is target specificity: these tests are intentionally narrow and can fail when backend lowering changes even if the surrounding C structure still looks correct.

## Test/Build Signals
- DejaGnu mode: `run`.
- Build flags: `-O2 -msse2`.
- Target gates: `sse2`.
- Runtime success depends on local `abort`/`__builtin_abort` checks or `check*` helpers reaching the end of execution without failure.
