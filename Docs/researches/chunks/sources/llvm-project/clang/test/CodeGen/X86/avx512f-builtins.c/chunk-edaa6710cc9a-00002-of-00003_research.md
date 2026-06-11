## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins.c`

This chunk is a Clang CodeGen regression test for AVX-512F intrinsic lowering. It defines many small `test_*` wrapper functions that call Intel intrinsic APIs and pair them with `// CHECK` expectations for generated LLVM IR. The visible checks verify both direct lowering to `llvm.x86.avx512.*` intrinsics and generic IR forms such as `shufflevector`, `select`, `extractelement`, `insertelement`, `trunc`, `and`, `icmp`, and nontemporal loads/stores.

Important covered intrinsic families:

- Scalar/vector FP helpers: `fixupimm`, `getexp`, `getmant`, `roundscale`, `scalef`, `sqrt`, `rcp14`, `rsqrt14`.
- FP/int conversions: rounded and truncating `cvt*`/`cvtt*` between scalar/vector FP and signed/unsigned integers, including `#ifdef __x86_64__` 64-bit forms.
- Permute/shuffle/unpack/broadcast/insert/extract operations: many validate exact `shufflevector` lane maps.
- Masked operations: normal mask merge, maskz zeroing, and mask2/mask3 variants; checks commonly assert `select <N x i1>`.
- Gather/scatter builtins: `i32`/`i64` index forms for `ps`, `pd`, `epi32`, `epi64`.
- Shift operations: immediate, scalar-count, and per-lane variable shifts for 32/64-bit lanes, including edge counts.
- Ternary logic: `_mm512_ternarylogic_*` and masked/maskz variants with explicit truth-table immediates.
- Compress operations: masked and maskz compress for `pd`, `ps`, `epi64`, `epi32`.
- Narrowing/saturation/truncation conversions: signed/unsigned saturation and plain truncation from epi32/epi64 to smaller lanes, plus store forms.
- Mask register operations: `_mm512_kand`, `kandn`, `kor`, `kxnor`, `kxor`, `kunpackb`, `_knot_mask16`, `_kshiftli_mask16`, `_kshiftri_mask16`, `_cvtmask16_u32`, `_cvtu32_mask16`, `_load_mask16`, `_store_mask16`, and `kortest*`.
- Streaming memory operations: `_mm512_stream_*` and `_mm512_stream_load_si512`, checked for 64-byte alignment and `!nontemporal` metadata.

Dependencies are Clang’s x86 intrinsic headers, AVX-512 target support, LLVM intrinsic naming stability, and the surrounding test harness definitions not visible here, especially `TEST_CONSTEXPR`, `match_m512*`, `match_v16si`, `match_v8di`, etc. The `CHECK-LABEL`/`CHECK` comments imply this file is run through FileCheck against emitted LLVM IR.

Integration role: this file protects Clang builtin/header behavior and LLVM IR lowering for AVX-512F intrinsics. It tests API surface compatibility, constant-expression support for many header intrinsics, correct mask merge/zero semantics, immediate decoding, lane ordering, and architecture-gated 64-bit scalar conversion variants.

Risks and fragile points:

- Many tests depend on exact IR spelling and lane maps; legitimate CodeGen canonicalization changes can require updates.
- Some scalar masked operations intentionally check expanded generic IR instead of target intrinsics, so optimization or builtin implementation changes may disturb line-by-line `CHECK-NEXT` sequences.
- Immediate operands are central to correctness; wrong constants alter shuffle/permutation semantics silently.
- Mask width matters: `__mmask8` vs `__mmask16` must match lane count.
- The visible chunk is partial, so includes, run lines, target attributes, and helper macro definitions are not available here.

Study notes: read this as a catalog of expected AVX-512F intrinsic lowering patterns. For new or modified intrinsics, compare three layers: the C intrinsic call, the expected LLVM IR intrinsic or generic vector operation, and the constexpr lane/value test when present. Masked forms usually follow a predictable pattern: compute the unmasked result, convert mask bits to vector predicates, then `select` between computed value and passthrough or zero.
