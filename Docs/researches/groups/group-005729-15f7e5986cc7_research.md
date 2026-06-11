## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlbf16-builtins.c`

Purpose: Clang CodeGen regression test for AVX-512 BF16 intrinsics when `+avx512bf16` and `+avx512vl` are enabled. It checks both IR lowering and constexpr folding across C/C++, 32/64-bit Apple Darwin triples, and the normal vs `-fexperimental-new-constant-interpreter` paths.

Important symbols/configuration:
- `RUN:` lines invoke `%clang_cc1` with `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`, and target features `+avx512bf16 +avx512vl`, then pipe IR to `FileCheck`.
- Includes `immintrin.h` for user-facing x86 intrinsics and `builtin_test_helpers.h` for `TEST_CONSTEXPR` and vector match helpers.
- Coverage is organized by intrinsic family:
  - BF16 conversion pair intrinsics: `_mm*_cvtne2ps_pbh`, `_mm*_mask*_cvtne2ps_pbh` -> `@llvm.x86.avx512bf16.cvtne2ps2bf16.{128,256,512}` plus `select` for masking.
  - Narrow conversion intrinsics: `_mm*_cvtneps_pbh`, masked variants -> `@llvm.x86.vcvtneps2bf16*` or `@llvm.x86.avx512bf16.mask.cvtneps2bf16.128`.
  - Dot-product intrinsics: `_mm*_dpbf16_ps`, masked variants -> `@llvm.x86.avx512bf16.dpbf16ps.{128,256}`.
  - Scalar/special cases: `_mm_cvtness_sbh` checks scalar-to-`__bf16` lowering via a masked vector intrinsic.
  - BF16-to-float expansion: `_mm*_cvtpbh_ps`, masked variants verify `fpext`, `shufflevector`, and `select` patterns.
- `TEST_CONSTEXPR(...)` lines validate constant-evaluable behavior for the conversion intrinsics, not just runtime lowering.

Dependencies/integration role:
- Depends on Clang’s x86 intrinsic headers mapping C intrinsics onto LLVM IR intrinsics and vector IR idioms.
- Integrates with LLVM’s lit/FileCheck test harness; this file is a backend-contract test for frontend intrinsic lowering and constexpr interpreter behavior.

Risks:
- Checks are intentionally IR-shape-sensitive; backend or header refactors that preserve semantics but change exact intrinsic names or masking strategy can break the test.
- Mask width handling is subtle here: some APIs take `__mmask8` while the checked IR uses `<4 x i1>` or `<8 x i1>` depending on element count after narrowing/packing.
- `_mm_cvtness_sbh` is indirectly checked through a vector intrinsic call pattern; if scalar lowering is reimplemented differently, this test may need coordinated updates.

Study notes:
- This file is useful for understanding how Clang models BF16 x86 intrinsics: true target intrinsics are used for narrowing/dot-product operations, while simple BF16-to-float expansion is emitted as generic IR (`fpext`/`shufflevector`/`select`).
- The masked tests show two different implementation styles: some intrinsics have dedicated masked LLVM intrinsics, others are emitted as an unmasked intrinsic followed by IR `select`.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlbitalg-builtins.c`

Purpose: Clang CodeGen and constexpr regression test for AVX-512 BITALG intrinsics under `+avx512bitalg +avx512vl`. It verifies that population-count and bitshuffle-mask intrinsics lower to the expected LLVM IR and remain constexpr-friendly in both legacy and experimental constant interpreters.

Important symbols/configuration:
- `RUN:` matrix mirrors the BF16 test: C/C++, x86_64/i386 Darwin, `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`, with and without `-fexperimental-new-constant-interpreter`.
- Includes `immintrin.h` and `builtin_test_helpers.h`.
- Popcount coverage:
  - `_mm256_popcnt_epi16`, `_mm_popcnt_epi16` and masked forms lower to `@llvm.ctpop.v16i16` / `@llvm.ctpop.v8i16` plus `select` for masks.
  - `_mm256_popcnt_epi8`, `_mm_popcnt_epi8` and masked forms lower to `@llvm.ctpop.v32i8` / `@llvm.ctpop.v16i8`.
- Bitshuffle coverage:
  - `_mm256_bitshuffle_epi64_mask`, `_mm_bitshuffle_epi64_mask` lower to `@llvm.x86.avx512.vpshufbitqmb.{256,128}`.
  - Masked forms check explicit `and <N x i1>` behavior, confirming that user masks are applied after intrinsic result generation.
- `TEST_CONSTEXPR` cases validate exact compile-time results for both popcount elementwise outputs and packed bitshuffle mask values like `0x55ff0101` / `0x0101`.

Dependencies/integration role:
- Relies on intrinsic header definitions to translate Intel-style APIs into either generic LLVM IR (`ctpop`) or x86-specific LLVM intrinsics (`vpshufbitqmb`).
- Serves as a frontend/backbone ABI test: it ensures Clang preserves vector widths, mask semantics, and constexpr support expected by downstream users of these intrinsics.

Risks:
- Because popcount uses generic `llvm.ctpop`, this test encodes an implementation choice; a future change to lower through a target intrinsic or different IR wrapper would require test updates.
- Masked bitshuffle checks depend on an `and` of mask vectors rather than a `select`; that distinction is semantically important and easy to regress during intrinsic-header or CodeGen refactors.
- The dense constexpr literals are effective but brittle; mistakes in lane order or signed byte/halfword interpretation can silently invalidate expected values.

Study notes:
- This file is a good contrast case with BF16 tests: BITALG popcount is mostly generic IR lowering, while `bitshuffle_epi64_mask` is target-specific.
- The constexpr assertions document the lane-level semantics better than the `CHECK` lines alone, especially for mask-producing intrinsics where IR only shows boolean-vector operations.
