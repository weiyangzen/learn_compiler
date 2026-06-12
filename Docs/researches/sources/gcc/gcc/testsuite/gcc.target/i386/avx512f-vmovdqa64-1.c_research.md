# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vmovdqa64-1.c

## Purpose
This is a compile-only GCC i386 testsuite case for aligned packed 64-bit integer moves. It compiles a small intrinsic driver and uses assembler scans to confirm that GCC lowers `_mm512_mask_mov_epi64`, `_mm512_maskz_mov_epi64`, `_mm512_load_epi64`, `_mm512_mask_load_epi64`, and 3 more to the expected AVX-512 instruction forms, including masked or rounded encodings when requested by the source.

## Important APIs/Data Structures
- Native SIMD and mask types used directly here: `__m512i`, `__mmask8`.
- Intrinsic entry points exercised in this file: `_mm512_mask_mov_epi64`, `_mm512_maskz_mov_epi64`, `_mm512_load_epi64`, `_mm512_mask_load_epi64`, `_mm512_maskz_load_epi64`, `_mm512_store_epi64`, `_mm512_mask_store_epi64`.
- The actual oracle is the DejaGNU assembler scanner, targeting mnemonics like `vmovdqa64`.

## Control Flow
- The driver function(s) `avx512f_test`, `_mm512_store_epi64`, `_mm512_mask_store_epi64` issue the requested intrinsic variants exactly once to make the backend emit the target instructions.
- Results are written back to volatile globals or named registers where needed, preventing the compiler from deleting the instructions as dead code.
- After compilation, the `dg-final` scan directives count bare, masked, zero-masked, and rounding/SAE forms in the generated assembly instead of running the binary.

## Dependencies
- Direct includes: `<immintrin.h>`.
- Build options requested by the file: `-mavx512f -O2 -fno-fuse-ops-with-volatile-access`.

## Integration Points
- The source lives under `gcc.target/i386`, so it plugs into GCC's target-specific testsuite and is meant to run under the DejaGNU harness rather than as a standalone program.
- The file also integrates directly with GCC's Intel intrinsic front end through `<immintrin.h>` or equivalent helper headers, so successful lowering depends on builtin expansion and x86 backend pattern selection.
- Its output is consumed by DejaGNU scan directives, making the generated assembly format part of the test contract in addition to simple compile success.

## Risks
- Assembler-scan tests are brittle by design: backend spelling changes, alternate but valid instruction selections, or register-allocation differences can break the test even when semantics are still correct.
- This case is specifically guarding masked, zeroing, mask3, or SAE/round-control forms, which are common places for builtin lowering regressions or missing instruction predicates.
- The file explicitly disables volatile-op fusion to keep the backend from folding away the instruction pattern the test wants to observe.

## Test/Build Signals
- Test mode: `dg-do compile`.
- Compiler options: `-mavx512f -O2 -fno-fuse-ops-with-volatile-access`.
- Primary success signal: the `dg-final` assembler scans find the expected count of `vmovdqa64` patterns.
