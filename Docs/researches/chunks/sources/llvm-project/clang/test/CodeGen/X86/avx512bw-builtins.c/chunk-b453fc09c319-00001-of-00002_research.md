## `sources/llvm-project/clang/test/CodeGen/X86/avx512bw-builtins.c`

**Purpose:**  
This is a Clang CodeGen regression test for AVX-512BW intrinsics. The visible chunk verifies that Clang lowers many `<immintrin.h>` AVX-512BW mask, byte, and word builtins to the expected LLVM IR patterns, while also checking compile-time constant evaluation through `TEST_CONSTEXPR`.

**Test configuration:**  
The file is run through `%clang_cc1` as both C and C++, with and without `-fno-signed-char`, targeting `x86_64-apple-darwin` with `-target-feature +avx512bw`. It uses `-flax-vector-conversions=none`, `-ffreestanding`, `-Wall`, `-Werror`, and `-Wsign-conversion`. The same matrix is repeated with `-fexperimental-new-constant-interpreter`, so the test also protects constexpr behavior in Clang’s newer interpreter.

**Dependencies:**  
It includes `<immintrin.h>` for x86 intrinsic declarations and `builtin_test_helpers.h` for `TEST_CONSTEXPR` plus vector match helpers such as `match_v64qi`, `match_v32hi`, `match_v64qu`, `match_v32hu`, and `match_v16si`.

**Important symbols and covered intrinsic groups:**  
The chunk starts with mask-register operations: `_knot_mask{32,64}`, `_kand_mask*`, `_kandn_mask*`, `_kor_mask*`, `_kxnor_mask*`, `_kxor_mask*`, `_kortest*`, `_ktest*`, `_kadd_mask*`, mask shifts, conversions, loads, and stores. These are checked as `<N x i1>` bitcasts, boolean vector ops, `llvm.x86.avx512.ktest*`, `llvm.x86.avx512.kadd.*`, `shufflevector`, scalar loads/stores, and integer comparisons.

The next large portion covers byte/word AVX-512BW arithmetic and comparison builtins: `_mm512_*cmp*_epi8/epi16/epu8/epu16_mask`, add/sub, saturating add/sub, min/max, averages, absolute value, multiply variants, madd variants, packs/unpacks, blends, mask moves, test/testn masks, movmask/movm, broadcasts, and permutes. The checks intentionally distinguish generic LLVM IR lowering such as `add`, `sub`, `icmp`, `select`, `sext`, `zext`, `trunc`, `shufflevector`, `llvm.sadd.sat`, `llvm.uadd.sat`, `llvm.ssub.sat`, `llvm.usub.sat`, `llvm.smin/smax/umin/umax`, and target intrinsics such as `llvm.x86.avx512.pack*`, `pavg.*`, `pshuf.b.512`, `pmul*`, `pmadd*`, `vpermi2var.hi.512`, and masked load/store intrinsics.

Shift-related tests are especially detailed. They cover variable and immediate logical/arithmetic shifts for 16-bit lanes, including edge cases for counts at or beyond element width, and scalar shift-count operands passed through `__m128i`. Byte-shift-by-128-bit-lane helpers `_mm512_bslli_epi128` and `_mm512_bsrli_epi128` are checked as lane-local `shufflevector` patterns with zero fill.

**Integration role:**  
This file sits in Clang’s CodeGen test suite and protects the ABI/codegen contract between Clang’s x86 intrinsic headers, builtin constant evaluation, and LLVM IR lowering. It is not executable application code; its public behavior is the generated IR matched by `FileCheck` and the successful compilation of constexpr assertions.

**Risks and maintenance notes:**  
The test is sensitive to exact LLVM IR spelling and canonicalization. Legitimate IR optimization or intrinsic-lowering changes can require updating many `CHECK` lines even when machine behavior is unchanged. It also tests both signed-char modes, so literals and vector casts using `char`, signed byte aliases, and unsigned byte aliases must remain intentional.

Many constexpr cases rely on wraparound, saturation, lane ordering, mask-bit ordering, and zero/merge masking semantics. These are good bug traps: changing helper macros, intrinsic definitions, or constant interpreter behavior can silently alter expected results. The chunk is partial, so additional functions and trailing checks may appear after the visible cutoff.

**Study notes:**  
Read this as a catalog of expected Clang lowering patterns for AVX-512BW byte/word intrinsics. The recurring structure is: a small `test_*` wrapper with `CHECK-LABEL`/`CHECK` IR expectations, followed by `TEST_CONSTEXPR` cases that verify compile-time semantics. For masked operations, `_mask_` variants should lower to compute plus `select` with the old value, while `_maskz_` variants select against zero. For mask-register operations, scalar `__mmaskN` values are modeled as `<N x i1>` vectors in IR.
