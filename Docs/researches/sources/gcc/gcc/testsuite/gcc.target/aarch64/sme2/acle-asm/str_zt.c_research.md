# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/str_zt.c

## Purpose
This file validates the SME2 ACLE `svstr_zt` builtin for storing the shared `zt0` tile state to memory. Instead of using the general test macros, it defines four tiny wrappers directly and checks that each lowers to a plain `str zt0` with the expected address arithmetic.

## Important APIs/Data Structures
- Wrapper macro: `PROTO`.
- Core intrinsics: `svstr_zt`, `svcntsb`.
- Feature-state defines: `STREAMING_COMPATIBLE`, `SHARED_ZT0`.
- Data shape is implicit: the operation targets the architectural `zt0` state rather than an SVE tuple object passed as a C value.

## Control Flow
Each `PROTO` expansion creates one function: a direct store to `[x0]`, byte-offset variants using `x0 + 1` and `x0 + 64`, and a VL-scaled address using `x0 + svcntsb()`. The test relies on those four wrappers to force the compiler to materialize plain add, large constant add, and `addsvl` forms before emitting the final `str zt0`.

## Dependencies
The file includes `test_sme2_acle.h` for prototype helpers and declares `STREAMING_COMPATIBLE` plus `SHARED_ZT0` before inclusion so the harness exposes the correct ACLE surface. It depends on the backend understanding streaming-compatible shared-`zt0` state.

## Integration Points
This is an integration point between ACLE stateful SME2 interfaces and AArch64 instruction selection. It specifically checks that source-level pointer arithmetic survives lowering without losing the dedicated `zt0` store instruction.

## Risks
The risk surface is mostly around mode/attribute handling. If the header stops exposing `svstr_zt` under the same `STREAMING_COMPATIBLE` and `SHARED_ZT0` conditions, or if address arithmetic is rewritten in a different but equivalent shape, the regex can fail even when the backend still produces a legal store.

## Test/Build Signals
All validation is compile-time via `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`. There is no runtime harness; success means GCC emitted the expected `str zt0` sequence for the four pointer forms.
