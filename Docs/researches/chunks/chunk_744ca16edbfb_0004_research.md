# Chunk Research: chunk_744ca16edbfb_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`
Line range: 16108-22274

## Scope

This chunk is entirely inside the `avx512bw.rs` SIMD test module. It begins in the tail of `test_mm256_cmpge_epi8_mask` and then covers a long sequence of `#[simd_test]` functions for AVX-512BW and AVX-512VL intrinsic wrappers. The chunk ends with the closing brace of the test module after tests for masked narrowing stores.

The visible code is validation code, not intrinsic implementation code. It constructs vector and mask inputs, calls public x86/x86_64 intrinsic APIs, and checks scalar masks or vector equality with assertion helpers. Many tests are `const fn`, exercising compile-time evaluability where the intrinsic wrapper supports it; others are ordinary `fn`, usually where the intrinsic or helper path is not const.

## APIs Exercised

Major intrinsic families visible in this chunk:

- Byte/word comparison masks: `_mm{,256,512}_{mask_,}cmpeq_*_mask`, `cmpneq`, generic `cmp`, and the visible tail of `cmpge` for signed/unsigned `epi8`, `epi16`, `epu8`, and `epu16`.
- Reductions for 128-bit and 256-bit byte/word vectors: `reduce_add`, `reduce_and`, `reduce_mul`, `reduce_max`, `reduce_min`, and `reduce_or`, with masked variants.
- Unaligned loads and stores: `_mm{,256,512}_loadu_epi8/epi16`, `_mm{,256,512}_storeu_epi8/epi16`, plus mask, maskz, and mask-store forms.
- Arithmetic and packing: `madd_epi16`, `maddubs_epi16`, signed saturating `packs_*`, unsigned saturating `packus_*`, and average `avg_epu8/epu16`.
- Word shifts: scalar-count, immediate-count, and per-lane-count `sll/slli/sllv`, `srl/srli/srlv`, and `sra/srai/srav` for `epi16`, including mask and maskz variants.
- Permute, blend, broadcast, unpack, move, set, shuffle, align, and lane-byte shift operations: `permutex2var_epi16`, `permutexvar_epi16`, `mask_blend`, `broadcastw/broadcastb`, `unpackhi/unpacklo`, `mask_mov`, `mask_set1`, `shufflelo/shufflehi`, `shuffle_epi8`, `bslli/bsrli`, and `alignr`.
- Mask/test and mask register helpers: `test/testn` byte/word mask intrinsics, `_store_mask32/64`, `_load_mask32/64`, `movepi*_mask`, `movm_epi*`, `_cvtmask32_u32`, `_cvtu32_mask32`, k-register boolean/arithmetic helpers (`kadd`, `kand`, `knot`, `kandn`, `kor`, `kxor`, `kxnor`), `kortest*`, `ktest*`, `kshiftli/kshiftri`, and `kunpackw/kunpackd`.
- Conversion and narrowing: `cvtepi16_epi8`, saturating signed `cvtsepi16_epi8`, saturating unsigned `cvtusepi16_epi8`, `cvtepi8_epi16`, `cvtepu8_epi16`, and masked store variants that narrow `epi16` to `epi8`.
- Sum-of-absolute-differences: `sad_epu8` and `dbsad_epu8` with mask and maskz forms.

The tests also use mask types `__mmask8`, `__mmask16`, `__mmask32`, and `__mmask64`, vector constructors such as `_mm512_set1_epi16`, `_mm256_set_epi8`, `_mm_setzero_si128`, and assertion helpers `assert_eq_m128i`, `assert_eq_m256i`, and `assert_eq_m512i`.

## Control Flow

Each test has a simple straight-line shape:

1. Build input vectors, masks, immediates, or memory buffers.
2. Call one intrinsic under the CPU feature set declared by `#[simd_test(enable = "...")]`.
3. Build the expected scalar or vector result.
4. Assert equality.

Masked tests consistently check inactive lanes by passing a zero mask and expecting either the passthrough `src` value for `mask` forms or zeros for `maskz` forms. Full-mask tests then verify the active operation. Immediate-control intrinsics use const generic immediates such as `_MM_CMPINT_LT`, shuffle controls like `0b00_01_01_11`, and byte-align counts such as `14`.

The only unsafe control-flow-relevant operations are local memory load/store tests. They call unsafe pointer APIs (`loadu`, `storeu`, masked load/store, mask load/store, and narrowing store intrinsics) on stack arrays or local vector storage, then immediately compare the resulting memory/vector content.

## State And Data Effects

- Most tests are pure local computations over SIMD vector values and integer masks.
- Masked load/store tests mutate local arrays or local vector variables through raw pointers. They intentionally leave inactive lanes at sentinel values such as `42` or `0`.
- Mask helper tests mutate small local flag outputs through `&mut u8` for `_kortest_mask*_u8` and `_ktest_mask*_u8`.
- Narrowing store tests write to local `__m128i` or `__m256i` storage via `*mut i8` casts and then compare the stored bytes.
- There is no global state, persistent state, heap allocation, I/O, or cross-test dependency visible in this chunk.

## Dependencies

- The chunk depends on the surrounding `avx512bw.rs` test module for imports, target gating, and helper definitions. The start of the module and earlier tests are outside this range.
- `#[simd_test(enable = "avx512bw")]` and `#[simd_test(enable = "avx512bw,avx512vl")]` come from the stdarch test infrastructure and provide CPU-feature gating for test execution.
- Assertion helpers `assert_eq_m128i`, `assert_eq_m256i`, and `assert_eq_m512i` are defined elsewhere in the test support code or earlier in the file.
- Intrinsic functions under test are defined earlier in `avx512bw.rs` or in sibling x86 modules re-exported into this module.
- The unsafe pointer tests rely on Rust pointer validity and layout compatibility for local arrays/vector storage, plus the intrinsic contracts for unaligned loads/stores.
- Some tests call `black_box(p)` to keep load pointers from being optimized away; the `black_box` import is outside the chunk.

## Risks And Invariants

- Lane ordering is the main correctness risk. Expected vectors use `_mm*_set_epi*` argument order, which is reverse of increasing memory order; several tests deliberately prove this mapping for load/store, unpack, shuffle, align, and conversion operations.
- Mask width must match lane count: 8 lanes for 128-bit `epi16`, 16 for 128-bit `epi8` or 256-bit `epi16`, 32 for 512-bit `epi16` or 256-bit `epi8`, and 64 for 512-bit `epi8`. A wrong mask type or literal width can silently test the wrong lanes.
- Mask semantics must distinguish merge forms from zeroing forms. The tests use zero masks to assert passthrough for `_mask_` functions and zero output for `_maskz_` functions.
- Immediate operands are compile-time constants and must remain within the intrinsic contract. Shift tests intentionally include boundary counts for k-mask shifts, including counts equal to or greater than mask width.
- Saturating conversions and packs depend on signedness. The tests use `i16::MAX`, `i16::MIN`, `i8::MAX`, and `u8::MAX as i8` to catch signed-vs-unsigned saturation mistakes.
- Several tests for variable right shifts use small positive inputs where the expected result is zero or two; these check basic semantics but do not cover negative arithmetic-shift sign extension in this chunk.
- The chunk contains at least one suspicious test pattern: `test_mm512_mask_maddubs_epi16`, `test_mm256_mask_maddubs_epi16`, and `test_mm_mask_maddubs_epi16` call `_mm*_mask_add_epi16` for the nonzero-mask case after first calling `_mm*_mask_maddubs_epi16` with a zero mask. This may be intentional reuse to validate mask merge layout, or it may be a copy/paste issue that leaves masked `maddubs` active-lane behavior under-tested.
- Another visible oddity is a byte-mask literal in `test_mm512_maskz_avg_epu8` with uneven underscore grouping (`000000000` and `0000000`). Rust accepts binary literals with arbitrary separators, but this shape is easy to misread during maintenance.
- This line range starts mid-test and ends at the module close, so standalone parsing of only the chunk text would fail at the beginning.

## Unresolved Cross-Chunk References

- The full body and name of the test that begins before line 16108 are outside this chunk; only its final statements for `_mm256_cmpge_epi8_mask` are visible.
- The intrinsic implementations being tested are outside this chunk, mostly earlier in the same source file.
- The test module setup, imports, feature-test macro definitions, and assertion helper implementations are outside this chunk.
- Earlier and later chunks are needed to determine whether every intrinsic family has complete unmasked, masked, and maskz coverage across all vector widths.
- The source of truth for const-vs-non-const test choice is not visible here; some tests are `fn` rather than `const fn` without local explanation.
