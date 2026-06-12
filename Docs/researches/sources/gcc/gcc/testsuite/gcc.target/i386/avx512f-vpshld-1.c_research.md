# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpshld-1.c

## Purpose

This file is a GCC target compile test for the AVX-512 instruction pattern implied by `avx512f-vpshld-1.c`.

It compiles a small intrinsic-based wrapper and uses DejaGnu assembler scans to verify that the backend emits the expected opcode forms rather than checking runtime results.

## Important APIs/Data Structures

The main APIs are the x86 intrinsic entry points used in `avx512f_test`: `_mm512_mask_shldi_epi16`, `_mm512_mask_shldi_epi32`, `_mm512_mask_shldi_epi64`, `_mm512_maskz_shldi_epi16`, `_mm512_maskz_shldi_epi32`, `_mm512_maskz_shldi_epi64`, `_mm512_shldi_epi16`, `_mm512_shldi_epi32`, and related variants.

## Control Flow

Control flow is minimal: `avx512f_test` performs one or more intrinsic calls in sequence so the compiler must lower each variant.

## Dependencies

Direct source dependencies are `immintrin.h`.

The file depends on GCC testsuite DejaGnu directives for execution mode and option selection: `dg-do compile `, `dg-options "-mavx512vbmi2 -O2" `.

## Integration Points

The integration point is the i386 backend code generator: successful compilation plus matching assembly confirms that the intrinsic headers, front end builtins, and backend instruction selection agree on opcode, operand width, and mask form.

Masked and zero-masked intrinsic variants specifically exercise EVEX predicate handling, which ties the test to `%k` register allocation and merge-vs-zero semantics in codegen.

## Risks

Because the test is assembly-pattern based, it is sensitive to backend spelling changes, instruction aliases, and optimizer rewrites that still produce correct behavior but different textual assembly.

Immediate-form coverage assumes the constant survives to final instruction selection; aggressive constant folding or alternate lowering paths could invalidate the exact assembler expectation.

## Test/Build Signals

Build signal: the file declares its mode through DejaGnu directives such as `dg-do compile` and explicit `dg-options`, so it is meant to be compiled by the GCC testsuite harness rather than linked into a standalone program.
