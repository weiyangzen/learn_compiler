# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-v1ti-ashiftrt-3.c

## Purpose
This compile-mode semantic test uses 128-bit scalar and vector forms to verify that SSE2-backed lowering preserves wide integer behavior in `sse2-v1ti-ashiftrt-3.c`. The file compares many constant shift, rotate, move, or logic cases against scalar reference computations instead of trusting the vectorized form by itself.

## Important APIs/Data Structures
- Key functions: `ashr`, `ashr_1`, `ashr_2`, `ashr_7`, `ashr_8`, `ashr_9`, `ashr_15`, `ashr_16`.
- Important target-facing types: `__int128`, `v1ti`, `ti`.
- Notable local/global data objects include `table`, which carry expected values, inputs, or dispatch tables for the check.

## Control Flow
There is no runtime path in this file. The source exists to drive front-end parsing and i386 backend lowering under the stated SSE2 flags, with success determined entirely at compile/test-harness time.

## Dependencies
- Primary codegen flags come from `dg-options`: `-O2 -msse2 -msse4.1`.

## Integration Points
- The main integration point is the DejaGnu testsuite driver, which compiles this file under the requested i386 target settings and interprets any local runtime failures or final directives.

## Risks
- The main risk is target specificity: these tests are intentionally narrow and can fail when backend lowering changes even if the surrounding C structure still looks correct.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-O2 -msse2 -msse4.1`.
- Runtime success depends on local `abort`/`__builtin_abort` checks or `check*` helpers reaching the end of execution without failure.
