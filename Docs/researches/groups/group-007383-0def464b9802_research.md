## `sources/mold/third-party/blake3/b3sum/src/unit_tests.rs`
- Purpose and role: unit-tests parser/formatter edge cases for the `b3sum` checkfile path layer, specifically `crate::parse_check_line` and `crate::filepath_to_string`, which sit between CLI text I/O and filesystem paths.
- Important symbols and dependencies: destructures `crate::ParsedCheckLine { file_string, is_escaped, file_path, expected_hash }`; compares against `blake3::Hash`; uses `std::path::Path`; exercises tagged form (`BLAKE3 (...) = ...`), untagged form (`hash  path`), escaping, Windows slash rules, and invalid character rejection.
- Risks and study notes: behavior is intentionally OS-divergent under `cfg!(windows)` and `cfg!(not(windows))`; parser rejects uppercase hex, malformed escapes, NUL, and replacement char, so compatibility with external checksum files depends on these strict rules; this file is the clearest spec for accepted checkfile syntax.

## `sources/mold/third-party/blake3/b3sum/tests/cli_tests.rs`
- Purpose and role: end-to-end CLI coverage for the built `b3sum` binary via `env!("CARGO_BIN_EXE_b3sum")`, validating stdout/stderr formats, exit behavior, and option interactions instead of internal APIs.
- Important symbols and dependencies: uses `duct::cmd` for process execution, `tempfile` and `std::fs` for fixtures, and direct `blake3` computations for expected outputs; covers `--tag`, `--raw`, `--no-names`, `--length`, `--seek`, `--keyed`, `--derive-key`, `--no-mmap`, `--check`, `--quiet`, globbing, newline/backslash escaping, and invalid Unicode handling.
- Risks and study notes: several tests are platform-gated and encode platform policy directly; `test_globbing` explicitly relies on glob expansion order and notes it may be fragile; `test_invalid_unicode_on_unix` short-circuits on platforms that refuse such filenames, so Linux is the strongest target for studying path edge cases.

## `sources/mold/third-party/blake3/benches/bench.rs`
- Purpose and role: nightly-only microbenchmark suite (`#![feature(test)]`) for compression primitives, SIMD backends, full hashing modes, XOF output, and reference-vs-optimized comparisons.
- Important symbols and dependencies: `RandomInput` randomizes both bytes and page offset to reduce cache/alignment artifacts; benchmarks call `blake3::platform::Platform` backends, `blake3::hash`, `blake3::Hasher`, `reference_impl::Hasher`, and optional `update_rayon`; many benches are cfg-gated for x86 SIMD, NEON, wasm SIMD, or `rayon`.
- Risks and study notes: these are performance probes, not correctness checks; unstable `test::Bencher` ties them to nightly Rust; `bench_two_updates` documents a specific parallelism-regression case and is useful for understanding the tree-splitting expectations in the core algorithm.

## `sources/mold/third-party/blake3/build.rs`
- Purpose and role: Cargo build script that selects Rust intrinsics, C intrinsics, or handwritten assembly implementations based on target, features, compiler capability, and toolchain quirks, then emits `cargo:rustc-cfg` flags consumed by the crate.
- Important symbols and configuration: feature/env probes include `CARGO_FEATURE_PURE`, `PREFER_INTRINSICS`, `NEON`, `NO_NEON`, `WASM32_SIMD`, and `BLAKE3_CI`; backend builders are `build_sse2_sse41_avx2_rust_intrinsics`, `build_sse2_sse41_avx2_assembly`, `build_avx512_c_intrinsics`, `build_avx512_assembly`, `build_neon_c_intrinsics`, `build_wasm32_simd`; `c_compiler_support()` distinguishes `NoCompiler`, `NoAVX512`, `YesAVX512`.
- Risks and study notes: build behavior is highly branchy and architecture-sensitive; `warn()` becomes fatal in CI; `use_msvc_asm()` and Windows target/toolchain detection are critical for cross-compiles; this file is the main map from Cargo features to low-level object selection and cleanup of generated `.asm` artifacts.

## `sources/mold/third-party/blake3/c/CMakeLists.txt`
- Purpose and role: C/C++/ASM build system for the standalone C library, packaging, install rules, SIMD backend selection, and optional oneTBB parallel support.
- Important symbols and configuration: chooses `BLAKE3_SIMD_TYPE` among `amd64-asm`, `x86-intrinsics`, `neon-intrinsics`, and `none`; defines per-compiler SIMD flags (`BLAKE3_CFLAGS_*`), source lists (`BLAKE3_AMD64_ASM_SOURCES`), shared-library export definitions, pkg-config generation, exported CMake package config, and optional `BLAKE3_USE_TBB`/`BLAKE3_FETCH_TBB`.
- Risks and study notes: SIMD choice depends on processor naming, compiler ID, pointer size, and ABI-specific flags, so portability bugs can hide here; TBB support adds C++20, RTTI/exception flag handling, and transitive linkage decisions; this file is the C-build analogue of `build.rs`, but with packaging/install concerns layered in.

## `sources/mold/third-party/blake3/c/CMakePresets.json`
- Purpose and role: predefined CMake configure/build presets for Visual Studio 2022 Windows builds, mainly for x64/x86/ARM64 MSVC workflows.
- Important symbols and configuration: `base` sets `binaryDir`; hidden `msvc` preset pins generator and vendor hostOS metadata; public configure presets are `x64-windows-msvc`, `x86-windows-msvc`, `arm64-windows-msvc`; build presets currently cover debug/release for x64 and x86.
- Risks and study notes: no non-Windows presets are provided here, and ARM64 has no build preset despite a configure preset; useful as a narrow developer convenience layer, not as the authoritative build logic.

## `sources/mold/third-party/blake3/c/blake3-config.cmake.in`
- Purpose and role: installed package-config template for downstream CMake consumers of the C library.
- Important symbols and dependencies: records `BLAKE3_USE_TBB`, conditionally runs `find_dependency(TBB @TBB_VERSION@)`, then includes generated `blake3-targets.cmake` and calls `check_required_components(blake3)`.
- Risks and study notes: downstream link success depends on this file staying consistent with how the library was built, especially around optional TBB; it is small but ABI-relevant because it controls exported dependency discovery.

## `sources/mold/third-party/blake3/c/blake3.c`
- Purpose and role: core C implementation of the BLAKE3 hasher state machine, tree hashing, XOF finalization, lazy CV-stack merging, and optional TBB-aware subtree parallel hook points.
- Important symbols and dependencies: key internal pieces are `blake3_chunk_state`, `output_t`, `chunk_state_*`, `output_chaining_value`, `output_root_bytes`, `compress_chunks_parallel`, `compress_parents_parallel`, `blake3_compress_subtree_wide`, `compress_subtree_to_parent_node`, `hasher_merge_cv_stack`, `hasher_push_cv`, `blake3_hasher_update_base`, and `blake3_hasher_finalize_seek`; depends on low-level primitives/macros from `blake3_impl.h`.
- Risks and study notes: this file contains the algorithmic subtlety of the implementation, especially subtree sizing, counter propagation, and the “lazy merging” strategy that avoids prematurely compressing a would-be root; explicit zero-length guards prevent UB from null `memcpy` inputs; `BLAKE3_USE_TBB` changes recursion joining but not public API shape.

## `sources/mold/third-party/blake3/c/blake3.h`
- Purpose and role: public C ABI header for the standalone library, exporting constants, visibility macros, struct layouts, and hasher lifecycle functions.
- Important symbols and configuration: version/size macros (`BLAKE3_VERSION_STRING`, `BLAKE3_KEY_LEN`, `BLAKE3_OUT_LEN`, `BLAKE3_BLOCK_LEN`, `BLAKE3_CHUNK_LEN`, `BLAKE3_MAX_DEPTH`); export controls via `BLAKE3_API`/`BLAKE3_PRIVATE`; public structs `blake3_chunk_state` and `blake3_hasher`; API entry points for init, keyed mode, derive-key mode, update, finalize, seek-finalize, reset, and optional `blake3_hasher_update_tbb`.
- Risks and study notes: struct layout is part of the ABI because callers stack-allocate `blake3_hasher`; comments explain why `cv_stack` is `MAX_DEPTH + 1`, which is a direct consequence of lazy merging in `blake3.c`; header/implementation version macros must stay synchronized.

## `sources/mold/third-party/blake3/c/blake3_avx2.c`
- Purpose and role: AVX2 `hash_many` backend in C intrinsics form, processing eight inputs in parallel and delegating any remainder to SSE4.1 or portable code.
- Important symbols and dependencies: `DEGREE = 8`; helper intrinsics wrappers like `loadu`, `storeu`, `addv`, `xorv`, `rot16/12/8/7`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`; core workers are `round_fn`, `blake3_hash8_avx2`, and exported `blake3_hash_many_avx2`; depends on `MSG_SCHEDULE`, `IV`, and public constants from `blake3_impl.h`.
- Risks and study notes: counter carry handling in `load_counters` and the transpose logic are the main correctness-sensitive areas; backend only covers the parallel compression path, not the whole hasher API; remainder dispatch means SSE4.1/portable code paths are part of AVX2 integration behavior.

## `sources/mold/third-party/blake3/c/blake3_avx2_x86-64_unix.S`
- Purpose and role: handwritten Unix x86_64 AVX2 assembly implementation of `blake3_hash_many_avx2`, used as a preferred high-performance backend when selected by the build.
- Important symbols and dependencies: exports both `_blake3_hash_many_avx2` and `blake3_hash_many_avx2`; handles 8-way fast path plus 4/2/1-input tail paths in one routine; embeds constant tables (`ADD0`, `ADD1`, `BLAKE3_IV_*`, `ROT16`, `ROT8`, `CMP_MSB_MASK`); includes Linux GNU-stack note and CET end-branch support.
- Risks and study notes: ABI details, stack alignment, register preservation, and tail-path correctness are all manual; the file is difficult to audit in isolation, so comparing it against `blake3_avx2.c` is the best study path; integration depends entirely on build-script/CMake backend selection.

## `sources/mold/third-party/blake3/c/blake3_avx2_x86-64_windows_gnu.S`
- Purpose and role: Windows GNU-toolchain variant of the handwritten x86_64 AVX2 `hash_many` assembly backend, adapted to Windows calling convention and nonvolatile register rules.
- Important symbols and dependencies: same exported symbol pair as the Unix file, but with Windows prologue/epilogue conventions, large stack frame, and explicit saves/restores for nonvolatile XMM registers (`xmm6`-`xmm15`); uses the same embedded constant tables and 8/4/2/1-input structure.
- Risks and study notes: this file is especially ABI-sensitive because it bridges AVX code with Windows x64 register preservation requirements; behavior should be studied alongside the Unix assembly and `blake3_avx2.c` to separate algorithmic logic from calling-convention scaffolding.
