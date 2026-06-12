# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vfmadd-1.c

## Purpose
This is a run-time AVX-512 regression test for forcing mask3 fused multiply-add code generation on fixed registers. It computes expected results in scalar or lane-wise form, executes `_mm512_mask3_fmadd_round_pd`, `_mm512_mask3_fmadd_round_ps`, and aborts on any mismatch so the file doubles as both a semantic check and a mask-behavior check.

## Important APIs/Data Structures
- Native SIMD and mask types used directly here: `__m512d`, `__mmask8`, `__m512`.
- Intrinsic entry points exercised in this file: `_mm512_mask3_fmadd_round_pd`, `_mm512_mask3_fmadd_round_ps`.
- The actual oracle is the DejaGNU assembler scanner, targeting mnemonics like `vfmadd231pd`, `vfmadd231ps`.

## Control Flow
- The test initializes concrete input vectors and forms its expected answer inline, without relying on external execution scaffolding visible in this file.
- It then invokes the unmasked form first and follows with masked, zero-masked, round-control, or mask3 variants when those entry points are present in the source.

## Dependencies
- Direct includes: `<x86intrin.h>`.
- Build options requested by the file: `-O2 -mavx512f`.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- The file also integrates directly with GCC's Intel intrinsic front end through `<immintrin.h>` or equivalent helper headers, so successful lowering depends on builtin expansion and x86 backend pattern selection.
- Its output is consumed by DejaGNU scan directives, making the generated assembly format part of the test contract in addition to simple compile success.

## Risks
- The run-time coverage is only as strong as the reference model in this file. If `CALC`/`compute_*` is wrong in the same way as the intrinsic expansion, the regression can slip through.
- Rounding-control tests here mostly validate that the rounded entry points execute and preserve lane-selection semantics; they do not exhaustively probe every IEEE corner case.

## Test/Build Signals
- Test mode: `dg-do unspecified`.
- Compiler options: `-O2 -mavx512f`.
- Primary success signal: the `dg-final` assembler scans find the expected count of `vfmadd231pd`, `vfmadd231ps` patterns.
