# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-v1ti-shift-3.c

## Purpose
This run-mode semantic test uses 128-bit scalar and vector forms to verify that SSE2-backed lowering preserves wide integer behavior in `sse2-v1ti-shift-3.c`. It is tagged for PR target/102986. The file compares many constant shift, rotate, move, or logic cases against scalar reference computations instead of trusting the vectorized form by itself.

## Important APIs/Data Structures
- Key functions: `ashl_v1ti`, `lshr_v1ti`, `ashr_v1ti`, `rotr_v1ti`, `rotl_v1ti`, `ashl_ti`, `lshr_ti`, `ashr_ti`.
- Important target-facing types: `__int128`, `v1ti`, `ti`.

## Control Flow
Runtime control flows through `ashl_v1ti`, `lshr_v1ti`, `ashr_v1ti`, `rotr_v1ti`, `rotl_v1ti`. The test sets up aligned vectors, scalar references, or volatile globals, invokes the target operation, then compares the observed result against a scalar expectation with `abort`-style failure paths. A loop over prepared inputs or a dispatch table amplifies coverage.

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
