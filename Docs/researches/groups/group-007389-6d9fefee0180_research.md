## `sources/mold/third-party/blake3/src/hazmat.rs`
- Purpose: exposes low-level BLAKE3 tree primitives for callers that need chunk/subtree chaining values instead of only root hashes. It is explicitly for advanced, correctness-sensitive use.
- Important symbols: `HasherExt` adds `new_from_context_key`, `set_input_offset`, and `finalize_non_root`; `max_subtree_len` and `left_subtree_len` encode tree-shape constraints; `Mode` selects regular hash, keyed hash, or derive-key behavior; `merge_subtrees_non_root`, `merge_subtrees_root`, and `merge_subtrees_root_xof` build parent/root outputs; `hash_derive_key_context` derives a `ContextKey`.
- Dependencies: built on `Hasher`, `Platform`, `CVWords`, constants like `CHUNK_LEN/KEY_LEN/OUT_LEN/IV`, and internal helpers such as `parent_node_output` and `hash_all_at_once`.
- Integration role: this is the public “sharp tools” layer above core hashing internals in `lib.rs`, enabling external protocols to reconstruct legal BLAKE3 trees while reusing the crate’s compression logic.
- Risks: misuse is easy. Non-zero offsets must be chunk-aligned and paired only with `finalize_non_root`; invalid subtree grouping can silently produce wrong hashes; merge helpers cannot validate tree shape. The many panic tests show the API relies on assertions for some invariants rather than type-level enforcement.
- Study notes: `max_subtree_len` uses trailing zeros of the chunk index to recover the largest admissible power-of-two subtree at an offset; `left_subtree_len` computes the canonical BLAKE3 left split; `test_grouped_hash`, `test_keyed_hash_xof`, and `test_derive_key` are the best executable examples of correct manual tree assembly.

## `sources/mold/third-party/blake3/src/io.rs`
- Purpose: small IO helpers for feeding `Hasher` efficiently from readers or files.
- Important symbols: `copy_wide` reads with a fixed 64 KiB buffer and updates the hasher, retrying on `Interrupted`; `maybe_mmap_file` conditionally memory-maps large regular files when the `mmap` feature is enabled.
- Dependencies: `copy_wide` only needs `std::io::Read` and `crate::Hasher`; `maybe_mmap_file` depends on `std::fs::File` metadata and `memmap2::Mmap`.
- Integration role: backing implementation for `Hasher::update_reader`, `update_mmap`, and `update_mmap_rayon` in `lib.rs`.
- Risks: mmap is intentionally wrapped in a crate-private unsafe abstraction because mapped bytes can mutate underneath readers; correctness degrades to wrong hashes or OS faults rather than Rust memory safety for public callers. The mmap heuristic is coarse: regular file and size >= 16 KiB.
- Study notes: the comments are important here; they document the crate’s memory-model reasoning and why mmap is kept internal rather than exposed as safe borrowed bytes.

## `sources/mold/third-party/blake3/src/join.rs`
- Purpose: abstracts recursive subtree hashing over serial vs Rayon-backed execution.
- Important symbols: `Join` trait mirrors `rayon::join`; `SerialJoin` executes both closures sequentially; `RayonJoin` delegates to `rayon_core::join` behind the `rayon` feature.
- Dependencies: no hashing logic directly, but it is consumed by generic functions like `Hasher::update_with_join`, `compress_subtree_wide`, and `hash_all_at_once`.
- Integration role: keeps the core tree-hashing algorithm generic over execution strategy without forking logic paths.
- Risks: trait bounds require `Send` on closures/results even for serial execution, so the abstraction is intentionally aligned to the parallel case.
- Study notes: the module docs explicitly say this used to be public and was re-privatized as an implementation detail; that explains why the trait is minimal and tightly shaped around current recursion needs.

## `sources/mold/third-party/blake3/src/lib.rs`
- Purpose: main crate implementation of BLAKE3, including public hash APIs, incremental `Hasher`, XOF reader, feature-gated IO/multithreading helpers, and platform dispatch.
- Important symbols/configuration: constants `OUT_LEN`, `KEY_LEN`, `BLOCK_LEN`, `CHUNK_LEN`, `MAX_DEPTH`, IV/message schedule/flag constants; `Hash` wraps 32-byte outputs with constant-time equality and hex conversion; `Output` models a pre-finalization compression state; `ChunkState` hashes within a chunk; `Hasher` manages incremental tree hashing with lazy CV stack merging; `OutputReader` provides extendable output and `Read`/`Seek` integration under `std`.
- Dependencies: internal modules `platform`, `portable`, `join`, `io`, `hazmat`; optional modules selected by cfgs (`traits`, SIMD backends, mmap/rayon support). External crates in visible code include `arrayref`, `arrayvec`, `constant_time_eq`, and optional `zeroize`.
- Integration role: this file is the control plane. All public APIs eventually flow through `hash_all_at_once`, `parent_node_output`, `ChunkState`, and the lazy-merging `Hasher` update/finalize path. `hazmat` and `traits` both extend or wrap types defined here.
- Risks: correctness depends on subtle tree invariants. `update_with_join` enforces subtree legality partly via `hazmat::max_subtree_len`; `finalize`/`finalize_xof` assert `initial_chunk_counter == 0`, so hazmat offset use is segregated. The lazy-merging algorithm is more complex than the reference implementation and is a key area for regression risk.
- Study notes: the core performance idea is `compress_subtree_wide`, which keeps multiple chaining values alive to maximize SIMD parent hashing, not just SIMD chunk hashing. `compress_subtree_to_parent_node` exists to avoid prematurely consuming a potential root node. `OutputReader::fill` amortizes XOF block generation when output is block-aligned.

## `sources/mold/third-party/blake3/src/platform.rs`
- Purpose: runtime/static platform selection layer that routes compression/hash-many/XOF work to portable or SIMD backends.
- Important symbols/configuration: `MAX_SIMD_DEGREE` and `MAX_SIMD_DEGREE_OR_2` are cfg-derived compile-time limits; `Platform` enum enumerates available backends (`Portable`, x86 SIMD variants, optional NEON/WASM SIMD); `detect`, `simd_degree`, `compress_in_place`, `compress_xof`, `hash_many`, `xof_many`, and explicit platform constructors provide the dispatch API.
- Dependencies: depends on `portable` as baseline implementation and on backend modules gated in `lib.rs`; x86 detection uses `is_x86_feature_detected!` when `std` is enabled.
- Integration role: central ABI/stability boundary between high-level hashing logic and architecture-specific implementations. `lib.rs` calls `Platform::detect()` and then uses the enum uniformly.
- Risks: safety relies on dispatch correctness. Unsafe backend calls are justified by prior feature detection or compile-time target guarantees. There are test-only feature short-circuits like `no_avx2`, `no_sse41`, etc., which affect detection behavior and are important for coverage.
- Study notes: `xof_many` only has an optimized AVX-512 Unix path in visible code; other platforms loop over `compress_xof`. The byte/word conversion helpers at the end are heavily reused and part of the stable internal data representation contract.

## `sources/mold/third-party/blake3/src/portable.rs`
- Purpose: pure-Rust baseline implementation of the BLAKE3 compression and “hash many” routines, used directly on unsupported targets and as the oracle for SIMD tests.
- Important symbols: `g` and `round` implement the BLAKE mixing function; `compress_pre` builds and runs the 16-word state across seven rounds; `compress_in_place` and `compress_xof` derive chaining-value and XOF outputs; `hash1` and `hash_many` handle whole-block chunk/parent hashing.
- Dependencies: relies on constants and helpers from `crate` and endianness helpers from `platform`.
- Integration role: functional reference within the optimized implementation, and the fallback used by `Platform::Portable`.
- Risks: although simpler than SIMD backends, it still encodes the exact flag, counter, and word-layout semantics. Any mismatch here would corrupt both fallback behavior and cross-backend test baselines.
- Study notes: `compress_xof` differs from `compress_in_place` by XORing both halves of the final state, matching BLAKE3 root-output semantics. The module tests only compare the portable logic against itself plus shared helpers; stronger cross-checks live in `test.rs`.

## `sources/mold/third-party/blake3/src/rust_avx2.rs`
- Purpose: AVX2-accelerated implementation for 8-way parallel hashing of fixed-size chunk/parent inputs.
- Important symbols: `DEGREE = 8`; low-level wrappers `loadu/storeu/add/xor/set1/set8`; vector rotations `rot16/12/8/7`; `round` is the transposed 8-lane compression round; `transpose_vecs` and `transpose_msg_vecs` rearrange message/state data into SIMD-friendly layout; `load_counters` prepares lane-wise counters; `hash8` processes eight inputs in parallel; `hash_many` batches inputs and falls back to `crate::sse41::hash_many` for leftovers.
- Dependencies: x86/x86_64 intrinsics, shared constants from `crate`, and SSE4.1 backend as the scalar/tail fallback.
- Integration role: selected by `Platform::AVX2` in `platform.rs` for `hash_many`; AVX2 does not expose custom `compress_in_place` here, only wide hashing.
- Risks: heavy unsafe code, pointer casting, prefetching, and manual transposition make this one of the highest-maintenance files. Counter-lane handling via `IncrementCounter` is subtle and validated by shared tests.
- Study notes: the implementation hashes multiple independent chunks/parents rather than one message faster. The transposition strategy is explicitly benchmark-driven; comments note LLVM/codegen tradeoffs and why the compression core is manually inlined.

## `sources/mold/third-party/blake3/src/rust_sse2.rs`
- Purpose: SSE2 implementation for both single-input compression/XOF and 4-way parallel hashing.
- Important symbols: `DEGREE = 4`; scalar wrappers around SSE2 intrinsics; `g1/g2`, diagonalization helpers, and `compress_pre` implement the transposed compression core; `compress_in_place` and `compress_xof` expose single-block operations; `round`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`, `hash4`, `hash1`, and `hash_many` cover wide hashing and fallback.
- Dependencies: x86 intrinsics plus crate constants/helpers; no stronger backend fallback is used, so leftovers are handled with local `hash1`.
- Integration role: used directly for `Platform::SSE2`, and also supplies `compress_in_place`/`compress_xof` for x86 platforms lacking SSE4.1/AVX2.
- Risks: large unsafe surface and handcrafted shuffle/blend logic. The file contains a custom `blend_epi16` shim because SSE2 lacks `_mm_blend_epi16`, which is a likely bug hotspot compared to the SSE4.1 version.
- Study notes: this backend is historically important enough that `test.rs` carries a dedicated regression test for a Windows SSE2 register-clobbering bug. The comments emphasize that message permutation layout is tuned around keeping `row1` unrotated.

## `sources/mold/third-party/blake3/src/rust_sse41.rs`
- Purpose: SSE4.1 implementation, structurally parallel to the SSE2 backend but using newer instructions for some blend operations.
- Important symbols: same overall structure as `rust_sse2.rs` with `DEGREE = 4`, but `compress_pre` uses `_mm_blend_epi16` directly instead of the SSE2 emulation helper.
- Dependencies: x86 intrinsics, crate constants/helpers, and the same shared tests model as SSE2.
- Integration role: used for `Platform::SSE41`, and also serves `Platform::AVX2` for single-input `compress_in_place`/`compress_xof` in `platform.rs`.
- Risks: logic duplication with SSE2 is large; keeping the two files behaviorally identical except for instruction selection is a maintenance concern. AVX2 depending on SSE4.1 for single-input compression means regressions here affect more than just the SSE4.1 platform path.
- Study notes: this file is worth comparing side-by-side with `rust_sse2.rs`; the main conceptual difference is instruction availability, not algorithm shape.

## `sources/mold/third-party/blake3/src/test.rs`
- Purpose: central correctness and regression test suite for public APIs, platform backends, fuzz-style coverage, IO helpers, serialization, zeroization, and historical bug cases.
- Important symbols/configuration: `TEST_CASES` captures boundary-heavy lengths; `paint_test_input` creates a 251-byte-cycle pattern to detect block/chunk misordering; shared helpers `test_compress_fn`, `test_hash_many_fn`, and `test_xof_many_fn` validate backend implementations against portable/reference behavior.
- Dependencies: reference implementation module `reference_impl` is used extensively as the semantic oracle; optional tests are gated on `std`, `mmap`, `rayon`, `serde`, `zeroize`, and target OS.
- Integration role: this file is the safety net tying together `lib.rs`, `platform.rs`, `portable.rs`, SIMD backends, IO, mmap, and trait features.
- Risks: some tests are environment-sensitive or intentionally partial. Fuzz counts vary between debug/release, mmap tests assume Linux `/proc/version` semantics in one case, and SIMD tests depend on runtime feature detection. Still, the suite is broad and directly targets historically fragile areas.
- Study notes: `test_compare_reference_impl`, `test_compare_update_multiple`, and `test_fuzz_hasher` are the highest-value behavior tests. `test_issue_206_windows_sse2` documents a concrete prior ABI/register bug. The Miri smoke test shows what subset of the API is expected to remain interpreter-friendly.

## `sources/mold/third-party/blake3/src/traits.rs`
- Purpose: optional integration layer implementing RustCrypto `digest`/`Mac` traits for `Hasher` and `OutputReader`.
- Important symbols/configuration: re-exports `digest`; implements `HashMarker`, `Update`, `Reset`, `OutputSizeUser`, `FixedOutput`, `FixedOutputReset`, `ExtendableOutput`, `ExtendableOutputReset`, `XofReader`, `KeySizeUser`, `BlockSizeUser`, `MacMarker`, and `KeyInit`.
- Dependencies: gated by `traits-preview`; relies on inherent `Hasher`/`OutputReader` methods and `digest::generic_array` types `U32` and `U64`.
- Integration role: adapts the crate to generic hashing/MAC ecosystems without changing core hashing logic.
- Risks: the feature is explicitly marked semver-unstable in `lib.rs` because upstream `digest` traits are preview-level. The trait `update`/`reset` impls intentionally call inherent methods with the same names; that is correct but easy to misread during maintenance.
- Study notes: tests verify parity between inherent and trait-driven flows, including reset variants and HMAC compatibility via `hmac::SimpleHmac<Hasher>`. The HMAC test is especially useful because BLAKE3 keyed hashing is not identical to HMAC, so the adapter must still satisfy generic HMAC expectations when wrapped externally.
