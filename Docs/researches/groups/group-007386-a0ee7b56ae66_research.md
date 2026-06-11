## `sources/mold/third-party/blake3/c/blake3_avx512_x86-64_windows_msvc.asm`
- Purpose: Windows/MSVC x86-64 AVX-512 assembly implementation of BLAKE3 low-level primitives, exporting `blake3_hash_many_avx512`, `blake3_compress_in_place_avx512`, and `blake3_compress_xof_avx512` with both decorated and undecorated symbol names.
- Important symbols: `_TEXT` contains the procedures; `_RDATA` defines constants such as `INDEX0/INDEX1` for lane permutation, `ADD0/ADD1/ADD16` for counter vector increments, `BLAKE3_BLOCK_LEN`, and `BLAKE3_IV[_0.._3]`.
- `blake3_hash_many_avx512` is the main wide-path kernel. It handles a 16-way ZMM path first, then falls back through 8-way YMM, 4-way, 2-way, and 1-way tails so one entry point can consume any remaining input count.
- The 16-way loop builds transposed message vectors from 16 independent inputs, performs the full 7-round BLAKE3 compression schedule in SIMD, then retransposes/stores 16 chaining values. Counter incrementing is vectorized with mask registers and carry handling.
- `blake3_compress_in_place_avx512` and `blake3_compress_xof_avx512` are single-block scalar-width entry points using AVX/AVX-512 instructions to accelerate one compression/XOF operation.
- ABI/integration role: must match the C declarations in `blake3_impl.h` and is selected from `blake3_dispatch.c` or exposed to Rust FFI through `src/lib.rs`.
- Visible portability/tooling note: comments show explicit `ml64.exe` syntax workarounds for broadcast memory operands, so the file is tailored to MSVC assembler limitations.
- Risks/study notes: this file is correctness-critical and hard to audit manually because it hand-unrolls the message schedule and tail handling; mistakes would most likely surface around counter carry propagation, flag application on final blocks, register preservation, or tail-path consistency with portable/SSE implementations.

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/Cargo.toml`
- Purpose: Rust crate manifest for test/benchmark bindings to the C BLAKE3 implementation, explicitly not intended for production use.
- Important configuration: `prefer_intrinsics` forces x86-64 builds away from assembly to C intrinsic implementations; `neon` enables NEON bindings without runtime detection; `tbb` enables multithreaded TBB-backed updates.
- Dependencies: build uses `cc` and `ignore`; tests/benches use `arrayref`, `arrayvec`, `page_size`, `rand`, `rand_chacha`, and a local `reference_impl`.
- Integration role: this crate sits on top of the C implementation, providing Rust FFI coverage plus benchmarking/test harnesses against the reference Rust implementation.
- Risks: `reference_impl = { path = "../../reference_impl" }` is intentionally relative to the repo layout, which is why `cross_test.sh` has to rewrite it; `#![feature(test)]` benches imply nightly Rust for benchmark runs.

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/benches/bench.rs`
- Purpose: benchmark harness comparing portable and SIMD-backed low-level C entry points plus high-level incremental hashing paths.
- Important symbols: `RandomInput` randomizes both bytes and starting page offset to reduce cache/alignment artifacts; `CompressInPlaceFn` and `HashManyFn` encode the FFI ABI under test.
- Coverage: benchmarks single-block compression, `hash_many` over chunk inputs and parent-node inputs, incremental `Hasher::update`, optional TBB update, and a special two-update benchmark guarding chunk-splitting behavior.
- Dependencies: relies on runtime detection helpers from `blake3_c_rust_bindings`, `arrayref`/`ArrayVec` for fixed-size input views, `page_size` for offset randomization, and unstable `test::Bencher`.
- Integration role: validates performance characteristics of the same symbols exported by the C code and assembly/intrinsic variants selected by the build.
- Risks/study notes: AVX-512 benches are not `cfg`-gated by architecture, only by runtime detection helpers exposed from the crate; benchmark results depend heavily on nightly toolchain behavior and host CPU features.

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/build.rs`
- Purpose: build script that compiles the underlying C/C++/assembly sources into linkable static objects for the Rust bindings crate.
- Important configuration helpers: target parsing (`is_x86_64`, `is_x86_32`, `is_armv7`, `is_aarch64`), Windows/MSVC detection (`is_windows_msvc`, `use_msvc_asm`), `BLAKE3_C_DIR_OVERRIDE`, and separate `new_build`/`new_cpp_build` flag setup.
- Build matrix: always builds base C sources; conditionally builds TBB C++; selects x86-64 assembly by default unless `prefer_intrinsics` is enabled; otherwise builds per-ISA intrinsic C objects with explicit compiler flags; optionally builds NEON.
- Integration role: this is the binding layer’s real source selection policy. It decides whether Rust FFI points at assembly, intrinsics, portable code, TBB, or NEON objects.
- Notable platform logic: Windows/MSVC uses `.asm`; Windows GNU/clang-cl uses `.S`; non-Windows assumes Unix-style assembly. It also emits `rerun-if-*` directives and deletes stray `.asm` files generated by clang-cl on Windows.
- Risks: `is_windows_msvc()` claims to check components “in steps” but indexes `target_components()[1..3]` directly, so unusual short target triples would panic; feature selection differs between compile time here and runtime dispatch in C, so mismatches matter.

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/cross_test.sh`
- Purpose: workaround script for `cross test` path-dependency limitations by cloning/rearranging the project into a temporary self-contained layout.
- Important behavior: clones the repo, moves `blake3_c_rust_bindings`, `reference_impl`, and `c/` into a flatter tree, rewrites the `reference_impl` path in `Cargo.toml`, sets `BLAKE3_C_DIR_OVERRIDE=./c`, writes a minimal `Cross.toml`, then runs `cross test`.
- Dependencies: requires `git`, `realpath`, `mktemp`, `sed`, and `cross`.
- Integration role: only test infrastructure, but directly coupled to the path assumptions embedded in `Cargo.toml` and `build.rs`.
- Risks/study notes: the script is intentionally brittle and layout-dependent; any repo restructuring or Cargo manifest change can silently break this relocation hack.

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/src/lib.rs`
- Purpose: safe-ish Rust wrapper around the C BLAKE3 hasher plus direct FFI exposure for low-level functions.
- Important symbols: constants `BLOCK_LEN`, `CHUNK_LEN`, `OUT_LEN`; `Hasher` wrapper over `ffi::blake3_hasher`; x86 feature probes `sse2_detected`, `sse41_detected`, `avx2_detected`, `avx512_detected`.
- `Hasher` methods mirror the C API: default, keyed, derive-key string/raw constructors; `update`; optional `update_tbb`; `finalize`; `finalize_seek`; `reset`.
- FFI layout: declares `#[repr(C)]` `blake3_chunk_state` and `blake3_hasher`, plus extern symbols for portable, x86, and optional NEON functions.
- Integration role: this is the Rust ABI contract for the C side. Build-time selection happens in `build.rs`, but this file fixes symbol names and struct layouts expected by Rust tests and benches.
- Risks: struct layout must stay exactly synchronized with the C headers/implementation; `new_derive_key` rejects embedded NUL via `CString`, while `new_derive_key_raw` bypasses that restriction; all low-level entry points remain `unsafe` and expose raw pointers directly.

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/src/test.rs`
- Purpose: correctness suite for the Rust bindings, comparing portable/SIMD/TBB-backed C behavior against the reference Rust implementation.
- Important symbols: BLAKE3 flag constants, `TEST_CASES`, `TEST_KEY`, `TEST_KEY_WORDS`, `paint_test_input`, and shared helpers `test_compress_fn`, `test_hash_many_fn`, `test_xof_many_fn`.
- Coverage: validates portable/SSE2/SSE4.1/AVX2/AVX512/NEON low-level functions, `xof_many` AVX-512 behavior on Unix, whole-hasher equivalence for regular/keyed/derive-key modes, update chunking, fuzzed incremental updates, `finalize_seek`, and `reset`.
- Dependencies: heavy use of `reference_impl`; `rand_chacha` provides deterministic fuzz seeds; `ArrayVec` and `arrayref` support fixed-size chunk/parent input packing.
- Integration role: this file is the main guard against ABI mismatches and SIMD path regressions across the C/Rust boundary.
- Risks/study notes: tests intentionally stress counter overflow/carry logic (`0`, `u32::MAX`, `i32::MAX`); pervasive `dbg!` calls will create noisy output and can slow debug test runs, but they make failing SIMD cases easier to localize.

## `sources/mold/third-party/blake3/c/blake3_dispatch.c`
- Purpose: runtime CPU-feature detection and dispatch layer selecting the best available BLAKE3 implementation on the current machine.
- Important symbols: `enum cpu_feature`, cached global `g_cpu_features`, x86 helpers `xgetbv`, `cpuid`, `cpuidex`, and dispatcher functions `blake3_compress_in_place`, `blake3_compress_xof`, `blake3_xof_many`, `blake3_hash_many`, `blake3_simd_degree`.
- Feature detection: checks SSE2/SSSE3/SSE4.1/AVX/AVX2/AVX512F/AVX512VL, including OSXSAVE/XGETBV gating so AVX/AVX-512 state is only used if enabled by the OS.
- Concurrency/configuration: optional atomics via `<stdatomic.h>`, Windows interlocked ops, or plain ints; `BLAKE3_TESTING` disables the static cache to allow manual control in tests.
- Integration role: central policy point between public C API and platform-specific backends declared in `blake3_impl.h` and compiled by `build.rs`.
- Visible risks: `blake3_compress_in_place` and `blake3_compress_xof` dispatch on `AVX512VL` alone, while `blake3_hash_many` and `blake3_simd_degree` require both `AVX512F|AVX512VL`; that asymmetry is worth checking even if current CPUs effectively pair them. `blake3_xof_many_avx512` is Unix-only, so Windows always falls back to repeated scalar `compress_xof`.
- Study note: `blake3_xof_many` explicitly guards `outblocks == 0` because the current assembly path always emits at least one block.

## `sources/mold/third-party/blake3/c/blake3_impl.h`
- Purpose: internal shared header defining flags, platform macros, constants, helper routines, and declarations for all portable/SIMD/TBB internals.
- Important configuration: architecture markers `IS_X86`, `IS_X86_64`, `IS_X86_32`, `IS_AARCH64`; `BLAKE3_USE_NEON` auto-enables on little-endian AArch64 unless overridden; `MAX_SIMD_DEGREE` is 16 on x86, 4 on NEON, else 1.
- Core constants/helpers: internal flags enum, `IV`, `MSG_SCHEDULE`, bit helpers `highest_one`, `popcnt`, `round_down_to_power_of_2`, counter split helpers, load/store helpers for little-endian words and CVs.
- Public internal ABI: declares dispatch functions, subtree compression helpers, portable implementations, ISA-specific implementations, and optional NEON/TBB entry points.
- Integration role: the C files and assembly backends all rely on this header for shared constants and identical function signatures; Rust FFI mirrors some of these layouts indirectly.
- Risks/study notes: this header is the main ABI authority for symbol signatures; any change to flags, `MAX_SIMD_DEGREE`, or struct assumptions elsewhere must stay synchronized across C, assembly, and Rust.

## `sources/mold/third-party/blake3/c/blake3_neon.c`
- Purpose: ARM NEON implementation of `hash_many`, with a 4-way vectorized fast path and scalar fallback to the portable compressor for single inputs.
- Important symbols: vector helpers (`loadu_128`, `storeu_128`, rotations, `set1_128`, `set4`), `round_fn4`, transpose helpers, `load_counters4`, `blake3_hash4_neon`, `hash_one_neon`, `blake3_hash_many_neon`.
- Implementation shape: `blake3_hash4_neon` transposes four independent inputs into lane-major vectors, runs seven BLAKE3 rounds using the shared `MSG_SCHEDULE`, then retransposes/stores four outputs.
- Integration role: provides the only NEON backend declared in `blake3_impl.h`, built by `build.rs` when requested or on AArch64, and dispatched from `blake3_dispatch.c` when `BLAKE3_USE_NEON == 1`.
- Visible limitations: `compress_neon` and `hash2_neon` are explicitly TODO; single-input fallback calls `blake3_compress_in_place_portable`, so NEON acceleration only appears in the 4-way batch path.
- Risks/study notes: big-endian ARM is hard-disabled; `rot8_128` contains compiler-specific branches (`__builtin_shufflevector` / `__builtin_shuffle`) that are potentially fragile across compiler versions.

## `sources/mold/third-party/blake3/c/blake3_portable.c`
- Purpose: scalar, portable reference-quality C implementation of BLAKE3 compression, XOF compression, and `hash_many`.
- Important symbols: `rotr32`, mixing function `g`, `round_fn`, `compress_pre`, `hash_one_portable`, and exported `blake3_compress_in_place_portable`, `blake3_compress_xof_portable`, `blake3_hash_many_portable`.
- Algorithm structure: `compress_pre` loads 16 block words, initializes the 16-word state from chaining value, IV, counter, block length, and flags, then runs the 7 BLAKE3 rounds using `MSG_SCHEDULE`.
- Integration role: baseline implementation used directly when no SIMD backend is available and indirectly as the correctness oracle in tests; NEON single-input fallback also depends on it.
- Study note: `blake3_hash_many_portable` is a simple serial loop over `hash_one_portable`, making it the semantic model for the vectorized batch implementations.
- Risks: because this is the fallback and oracle, any subtle bug here contaminates both the non-SIMD path and many cross-check tests.

## `sources/mold/third-party/blake3/c/blake3_sse2.c`
- Purpose: SSE2 x86 implementation of both single-block compression/XOF and 4-way `hash_many`.
- Important symbols: lane helpers (`loadu`, `storeu`, `addv`, `xorv`, rotations), `g1/g2`, `diagonalize`/`undiagonalize`, `blend_epi16`, scalar-width `compress_pre`, vectorized `round_fn`, transpose helpers, `load_counters`, `blake3_hash4_sse2`, `hash_one_sse2`, `blake3_hash_many_sse2`.
- Implementation shape: single-block compression packs the BLAKE3 state into four `__m128i` rows and manually permutes message words each round; batched hashing transposes four independent inputs into 16 message vectors and runs the full 7-round schedule in parallel.
- Integration role: one of the runtime-dispatched x86 backends in `blake3_dispatch.c`; also reachable from Rust FFI and test/bench code.
- Notable low-level detail: `load_counters` handles incrementing 64-bit counters across four lanes with explicit carry detection, which is a common SIMD correctness hazard and is directly stressed by tests.
- Risks/study notes: SSE2 lacks blend/byte-rotate conveniences, so the implementation relies on custom shuffles and `blend_epi16`; this makes the message permutation logic dense and easy to break during maintenance.
