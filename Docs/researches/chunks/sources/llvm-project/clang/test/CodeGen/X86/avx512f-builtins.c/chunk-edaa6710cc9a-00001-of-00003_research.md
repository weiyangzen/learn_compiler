## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`

This chunk is the beginning of a Clang CodeGen regression test for AVX-512F intrinsic lowering. It compiles the same source as C and C++ for Darwin and Windows MSVC triples, with `+avx512f`, `-ffreestanding`, strict vector conversion settings, warnings as errors, and also repeats all runs with `-fexperimental-new-constant-interpreter`. Output is LLVM IR checked by `FileCheck`.

Important configuration and dependencies:
- Includes `<immintrin.h>` for AVX/SSE intrinsic declarations.
- Includes `"builtin_test_helpers.h"` for `TEST_CONSTEXPR` and vector matcher helpers such as `match_m512`, `match_m512d`, `match_v16si`, `match_v8di`, `match_m128`, and related helpers.
- Uses AVX-512 vector/mask types: `__m512`, `__m512d`, `__m512i`, `__mmask8`, `__mmask16`, plus SSE/AVX subvector types like `__m128`, `__m128d`, `__m128i`, `__m256d`, and `__m256i`.

The visible tests are small wrapper functions named `test_*` that call one intrinsic each and assert the expected LLVM IR pattern. Coverage includes:
- Floating-point math: sqrt, rsqrt14, add/sub/mul/div, scalar `ss`/`sd` forms, min/max, and rounded variants.
- FMA families: `fmadd`, `fmsub`, `fnmadd`, `fnmsub`, `fmaddsub`, `fmsubadd`, including mask, maskz, mask3, rounded, `ps`, and `pd` variants.
- Memory operations: aligned/unaligned loads and stores, masked loads/stores, expected alignments `1` vs `64`, and `llvm.masked.load/store`.
- Mask operations and blends: `knot`, mask comparisons, mask blends, mask/z masking via LLVM `select`.
- Integer arithmetic/logical operations: add/sub/mul, `mullo`, `mul_epi32`, `mul_epu32`, and/or/xor/andnot.
- Shuffles/extracts: unpack hi/lo, alignr, extract 128/256-bit lanes, movedup.
- Comparisons: integer signed/unsigned comparisons and floating `cmp_ps/pd_mask` predicates covering many `_CMP_*` constants.
- Conversions: sign/zero extension from 8/16/32-bit lanes to 32/64-bit lanes.
- Rotates/shifts: `rol`, `ror`, variable rotates, immediate shifts, and mask/maskz forms.
- Special/target-specific intrinsics: fixupimm, comi round, undefined vector constructors.

Integration role:
- This file validates Clang’s frontend intrinsic headers and CodeGen lowering, not runtime execution.
- `FileCheck` expectations confirm whether intrinsics lower to generic LLVM operations like `fadd`, `fsub`, `icmp`, `fcmp`, `shufflevector`, `select`, `sext`, `zext`, `llvm.fma`, `llvm.sqrt`, `llvm.fshl/fshr`, or to x86-specific LLVM intrinsics such as `llvm.x86.avx512.*`.
- `TEST_CONSTEXPR` cases additionally verify constant evaluation semantics for many builtins, including mask lane selection and edge cases such as shift counts equal to or greater than lane width.

Risks and maintenance notes:
- The test is intentionally brittle around LLVM IR spelling, intrinsic names, alignment metadata, and generated instruction forms; backend or IR canonicalization changes can require coordinated `CHECK` updates.
- Mask semantics are a major risk area: `__mmask8` vs `__mmask16`, lane count truncation, maskz zeroing, mask merge-source behavior, and mask3 fallback operands are all tested repeatedly.
- Some wrappers have unused parameters, likely tolerated because the file is focused on intrinsic lowering under `-Wall -Werror`; changes must avoid introducing new warnings.
- Immediate operands matter: rounding constants, comparison predicates, shift counts, and extract indices are part of the tested ABI-facing intrinsic contract.
- This is only chunk 1 of 3; later parts may continue the fixupimm and remaining AVX-512F builtin coverage, so conclusions should stay limited to the visible portion.
