## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`

This chunk is a Clang CodeGen regression test for AVX-512F and related x86 intrinsic lowering. It defines many small `test_*` wrapper functions that call Intel-style intrinsics, then uses `// CHECK` directives to verify emitted LLVM IR patterns and `TEST_CONSTEXPR(...)` cases to verify constant-evaluation behavior for intrinsic macros/functions where supported.

Important covered intrinsic families include masked and maskz operations, expand/compress load/store, casts between `__m128`, `__m256`, `__m512`, integer and FP vector types, scalar conversions, set/setr/set1/setzero constructors, min/max, abs, roundscale/floor/ceil, gather/scatter, and `permutex2var`. The tests distinguish expected lowering styles: direct LLVM x86 intrinsics such as `@llvm.x86.avx512.mask.expand`, generic IR such as `fpext`, `sitofp`, `uitofp`, `bitcast`, `shufflevector`, `select`, `extractelement`, `insertelement`, and masked memory intrinsics such as `@llvm.masked.expandload`, `@llvm.masked.compressstore`, `@llvm.masked.load`, and `@llvm.masked.store`.

Key symbols and patterns:
- `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256i`, `__m128`, `__m128d`, `__m128i` are the central vector ABI types.
- `__mmask8` and `__mmask16` drive lane selection for merge-mask and zero-mask variants.
- `_MM_FROUND_*` constants are used to verify rounding-mode intrinsic lowering.
- `TEST_CONSTEXPR` plus match helpers such as `match_m512`, `match_m512d`, `match_m512i`, `match_v16si`, `match_v8di`, `match_v64qi`, etc. validate compile-time element results.
- `#ifdef __x86_64__` gates 64-bit scalar conversion intrinsics, matching ABI availability.

Dependencies visible in the chunk are Clang’s x86 intrinsic headers/types, LLVM FileCheck syntax, LLVM IR intrinsic names, and local test helper macros/types defined earlier in the same file. The chunk relies heavily on exact IR shape, including `poison`, `freeze`, `zeroinitializer`, vector masks produced via bitcasts, and lane-ordering through `shufflevector`.

Integration role: this file sits in Clang’s X86 CodeGen test suite and protects the frontend’s builtin/intrinsic mapping. It checks both semantic element results for constant expressions and the IR contract that later LLVM optimization/codegen stages consume. The tests are ABI-relevant because they exercise vector casts, scalar/vector conversion behavior, mask widths, lane ordering, and unaligned masked memory operations.

Risks and maintenance notes:
- FileCheck expectations are brittle when LLVM IR canonicalization changes, especially around `freeze poison`, `shufflevector`, `select`, and temporary bitcasts.
- Mask tests depend on precise lane numbering; changes to intrinsic definitions or helper macros can silently invert expected behavior if not covered by `TEST_CONSTEXPR`.
- Some checks validate generic IR rather than x86-specific intrinsics, so backend changes may not be relevant while frontend lowering changes are.
- The visible chunk starts mid-test, so earlier run lines, includes, target attributes, helper definitions, and full file context are not available here.

Study notes: focus on the recurring intrinsic triads: unmasked, `_mask_` merge, and `_maskz_` zeroing. For most operations, masked lowering is “compute full vector, then `select` with old value or zero.” Conversion tests are useful examples of when Clang emits generic IR (`sitofp`, `uitofp`, `fpext`) versus target intrinsics. Constructor tests document AVX-512 lane order: `_set_*` arguments are reversed into lane 0..N, while `_setr_*` preserves source order.
