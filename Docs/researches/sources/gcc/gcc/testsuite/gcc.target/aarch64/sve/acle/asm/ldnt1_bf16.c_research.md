# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ldnt1_bf16.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for non-temporal loads of `svbfloat16_t` values from `bfloat16_t` memory. It defines 16 macro-generated functions, from `ldnt1_bf16_base` through `ldnt1_vnum_bf16_x1`, to prove that typed and overloaded load intrinsics collapse to `ldnt1h` with the expected addressing modes.

## Important APIs/Data Structures
The important entry points are `svldnt1_bf16`, `svldnt1`, `svcnth`, `svldnt1_vnum_bf16`, `svldnt1_vnum` plus the `TEST_LOAD` harness from `test_sve_acle.h`. The effective data model is a predicate-controlled vector result in `z0`, a base pointer in `x0`, an optional index/vector-number in `x1`, and VL-sized offsets synthesized with `svcnth`.

## Control Flow
Each test function is declared immediately after a comment block that encodes the required assembly regex, and the DejaGnu body check matches the compiler output against that block. The cases walk base addressing, scaled register indexing by 2-byte elements, positive and negative `mul vl` displacements, and `vnum` forms including a dynamic vector-number path that materializes the byte stride via `cntb` plus `madd`.

## Dependencies
The file depends on `test_sve_acle.h`, the Arm SVE ACLE type system, and the GCC testsuite's `check-function-bodies` machinery. The `ldnt1_*` files also carry a `check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } }` gate, so they only participate on targets where the backend is expected to emit stable 64-bit address code.

## Integration Points
Its integration point is the AArch64 code-generation pipeline: overloaded intrinsic resolution must select the same lowering as the typed `svldnt1_bf16`-style spellings, and the backend must preserve the exact non-temporal load mnemonic and address arithmetic shape.

## Risks
The test is intentionally strict about address formation, so backend rewrites around `incb`, `decb`, `madd`, or equivalent precomputed offsets can break it even when semantics stay correct. The comments already tolerate some alternates, but they still assume this file's specific `ldnt1h`-centric lowering strategy and do not validate runtime memory behavior.

## Test/Build Signals
Build confidence comes from a compile-only assembly scan rather than execution: `dg-final` runs `check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } }`, and the interesting mnemonics in the expected bodies are `ldnt1h`, `incb`, `decb`, `cntb`, `madd`. There is no runtime oracle here; success means the backend emitted the expected textual form for every wrapper function.
