## `sources/mold/third-party/mimalloc/src/segment-map.c`
Purpose: maintains a sparse global bitmap that marks which aligned address regions currently contain mimalloc segment metadata, so arbitrary pointers can be checked for heap membership quickly.

Important symbols/configuration: `MI_SEGMENT_MAP_MAX_ADDRESS` bounds tracked VA space differently for 32-bit vs 64-bit and ASAN builds; `mi_segmap_part_t` stores one on-demand bitmap chunk plus its `memid`; `mi_segment_map_index_of` computes `(part, word index, bit index)` and lazily allocates bitmap parts.

Dependencies/integration: uses `_mi_ptr_segment`, `_mi_ptr_cookie`, `_mi_arena_contains`, `_mi_os_alloc/_free`, and atomic CAS/load helpers; `_mi_segment_map_allocated_at` and `_mi_segment_map_freed_at` are called from segment lifecycle code in `segment.c`; `mi_is_in_heap_region` is the exported pointer-membership API.

Risks/study notes: correctness depends on segment alignment invariants and cookie validation; arena-backed segments are intentionally skipped because arena lookup is the primary path; destruction is explicitly “unsafe” and assumes no concurrent users.

## `sources/mold/third-party/mimalloc/src/segment.c`
Purpose: core segment/page manager for mimalloc, covering commit-mask bookkeeping, slice-span allocation, segment OS allocation/free, delayed purge/decommit, abandonment/reclaim, and huge-page handling.

Important symbols/configuration: `mi_commit_mask_*` helpers model committed/purgeable ranges; slices are the internal allocation unit and are bucketed by `mi_slice_bin`; `mi_segment_alloc`, `mi_segments_page_alloc`, `_mi_segment_page_alloc`, and reclaim/abandon paths are the main entry points. Behavior is gated by options/macros such as `MI_SECURE`, `MI_HUGE_PAGE_ABANDON`, `mi_option_purge_delay`, `mi_option_target_segments_per_thread`, and arena suitability checks.

Dependencies/integration: heavily coupled to `internal.h` types (`mi_segment_t`, `mi_page_t`, `mi_slice_t`, `mi_segments_tld_t`), OS/arena primitives (`_mi_arena_alloc_aligned`, `_mi_arena_free`, `_mi_os_commit`, `_mi_os_purge`, `_mi_os_protect`), stats (`_mi_stat_*`), the segment map, and page/heap helpers like `_mi_page_reclaim`, `_mi_page_free_collect`, and `_mi_heap_by_tag`.

Risks/study notes: this file encodes many allocator invariants, especially around `slice_count`, `slice_offset`, `block_size`, and `segment->used/abandoned`; reclaim and purge paths mix lock-free state changes with thread ownership transitions, so races and accounting bugs would be subtle; huge segments bypass several normal invariants, so study huge-page branches separately from normal segments.

## `sources/mold/third-party/mimalloc/src/static.c`
Purpose: builds a single translation unit version of mimalloc intended for static override linking, so allocator symbols can outrank libc allocation functions.

Important symbols/configuration: feature-test macros are adjusted before includes; the file directly `#include`s all major implementation `.c` files, plus the OS X zone override when `MI_OSX_ZONE` is enabled.

Dependencies/integration: this is a build-composition file, not runtime logic; it depends on the included sources remaining self-consistent when compiled together.

Risks/study notes: TU amalgamation can change warning behavior, macro scope, and symbol visibility; order matters because some included sources depend on declarations from earlier ones.

## `sources/mold/third-party/mimalloc/src/stats.c`
Purpose: owns mimalloc’s statistics counters, merging, formatted printing, JSON export, and lightweight process timing/info collection.

Important symbols/configuration: `mi_stat_update` distinguishes thread-local stats from `_mi_stats_main` and uses atomics only for the shared main aggregate; `_mi_stats_print` emits the human-readable report; `mi_stats_get_json` serializes `_mi_stats_main`; timing uses `_mi_prim_clock_now` and `mi_process_info` overlays platform data onto allocator-derived committed memory fields.

Dependencies/integration: depends on atomic helpers, platform primitives from `mimalloc/prim.h`, `_mi_stats_main`, bin-size helpers like `_mi_bin_size`, and allocator APIs like `mi_rezalloc` for dynamic JSON buffers.

Risks/study notes: peak/current accounting across merged thread stats is approximate by design; `mi_stat_counter_print_avg` divides `total` by itself, so it prints `1.0 avg` for any nonzero counter, which looks intentionality-suspicious; JSON/human output reflects main-aggregate state only after merge/reset discipline.

## `sources/mold/third-party/mimalloc/test/CMakeLists.txt`
Purpose: defines a small CMake test project for installed mimalloc packages, especially override-linking scenarios.

Important symbols/configuration: requires `find_package(mimalloc 2.2 CONFIG REQUIRED)`; builds dynamic and static override executables, including one that links the raw object file `${MIMALLOC_OBJECT_DIR}/mimalloc${CMAKE_C_OUTPUT_EXTENSION}`; default build type is inferred from build directory name.

Dependencies/integration: consumes install-time variables such as `MIMALLOC_LIBRARY_DIR`, `MIMALLOC_VERSION_DIR`, `MIMALLOC_OBJECT_DIR`, and `MIMALLOC_INCLUDE_DIR`; links either `mimalloc` or `mimalloc-static`.

Risks/study notes: comments note that static-library override can fail if link order puts CRT symbols first; this file validates packaging/linking behavior more than allocator internals.

## `sources/mold/third-party/mimalloc/test/main-override-dep.cpp`
Purpose: a DLL-side allocation test for issue `#981`, verifying that code compiled independently of mimalloc still has its `new[]/delete[]` traffic overridden correctly at runtime.

Important symbols/configuration: `TestAllocInDll::GetString()` allocates `char[128]`, fills it manually, converts to `std::string`, then deletes the array.

Dependencies/integration: paired with `main-override-dep.h` and intended to be imported by a separate override test project.

Risks/study notes: depends on C runtime functions `memset`/`memcpy` being available through transitive includes; small but useful cross-module override smoke test.

## `sources/mold/third-party/mimalloc/test/main-override-dep.h`
Purpose: exports the DLL test surface used by the override tests.

Important symbols/configuration: defines `TestAllocInDll` with `__declspec(dllexport) std::string GetString();`, so this header is Windows-specific in its current form.

Dependencies/integration: consumed by the corresponding `.cpp` and by the external test project mentioned in comments.

Risks/study notes: no non-Windows export macro abstraction is present here; portability is intentionally limited to the DLL test case.

## `sources/mold/third-party/mimalloc/test/main-override-static.c`
Purpose: manual/static override exerciser that mixes standard allocation calls with direct mimalloc APIs and contains many opt-in diagnostic subtests.

Important symbols/configuration: includes both `<mimalloc.h>` and `<mimalloc-override.h>` so `malloc/free/...` are macro-redefined; `main` currently runs a small mixed-allocation sequence and switches the default heap via `mi_heap_set_default`; many helpers test invalid frees, canary leaks, huge allocs, arena APIs, and OS-memory management.

Dependencies/integration: exercises public APIs such as `mi_heap_new`, `mi_reserve_os_memory_ex`, `mi_manage_os_memory_ex`, `mi_heap_visit_blocks`, and Windows `VirtualAlloc` for managed-memory tests.

Risks/study notes: many helper paths intentionally trigger UB or allocator assertions and are commented out by default; this file is best read as a sandbox for reproducing issues, not as an always-pass regression suite.

## `sources/mold/third-party/mimalloc/test/main-override.c`
Purpose: minimal C override test proving that including `mimalloc-override.h` redirects libc-style allocation APIs and interoperates with realloc-family variants.

Important symbols/configuration: `main` uses `malloc/free/realloc/reallocarray/reallocarr` and finally calls `mi_stats_print(NULL)`; `mi_version()` is used to force linkage.

Dependencies/integration: depends on platform support for `reallocarray`/`reallocarr` via the override header and underlying mimalloc exports.

Risks/study notes: this is a smoke test, not a correctness oracle; portability may vary because `reallocarr` is not universal outside BSD-like environments.

## `sources/mold/third-party/mimalloc/test/main-override.cpp`
Purpose: C++ override and regression driver covering `new/delete`, STL allocators, cross-thread frees, abandoned-page scenarios, and assorted issue reproductions.

Important symbols/configuration: `various_tests`, `test_mixed1`, and optionally many issue-specific helpers run from `main`; Windows builds can include `<mimalloc-new-delete.h>` and optional DLL test logic; `thread_local MTest tlVariable` probes destruction behavior.

Dependencies/integration: uses public C and C++ mimalloc surfaces (`mi_strdup`, aligned allocators, STL allocator templates, heaps, stats), plus `std::thread`, `std::future`, `std::vector`, and OS sleep primitives.

Risks/study notes: many helpers intentionally stress abandonment and cross-thread free semantics that map directly onto `segment.c`; several issue tests are disabled or platform-guarded, so coverage depends heavily on manual toggling.

## `sources/mold/third-party/mimalloc/test/main.c`
Purpose: simple end-to-end C sample that allocates small, large, aligned, and heap-owned objects, then forces collection and stats output.

Important symbols/configuration: `test_heap` demonstrates `mi_heap_new` + `mi_heap_destroy`; `test_large` repeatedly touches large allocations but is disabled by default.

Dependencies/integration: uses only public API functions, making it a basic embedding/sample-style test.

Risks/study notes: light coverage only; useful as a sanity check for build/link/runtime wiring rather than deep allocator validation.

## `sources/mold/third-party/mimalloc/test/test-api-fill.c`
Purpose: API regression suite for zero-initialization guarantees and, in debug builds, allocator fill patterns for uninitialized/freed memory.

Important symbols/configuration: `CHECK_BODY` from `testhelper.h` structures each case; tests span `mi_zalloc*`, `mi_calloc*`, `mi_rezalloc*`, `mi_recalloc*`, aligned variants, and debug-fill checks behind `MI_DEBUG >= 2` and sanitizer guards.

Dependencies/integration: relies on public APIs plus compile-time constants like `MI_SMALL_SIZE_MAX`, `MI_MAX_ALIGN_SIZE`, `MI_DEBUG_UNINIT`, and `MI_DEBUG_FREED`.

Risks/study notes: debug-fill expectations are explicitly disabled under Valgrind/ASAN/guarded modes, so results are build-configuration-sensitive; helper loops are exhaustive byte checks and assume returned buffers are directly readable after free in relevant debug modes.

## `sources/mold/third-party/mimalloc/test/test-api.c`
Purpose: broad API surface test for allocation edge cases, alignment semantics, heap APIs, STL allocators, and selected regressions.

Important symbols/configuration: exercises zero-size allocation, overflow failures, `posix_memalign`, many aligned-allocation permutations including very large alignments, `realloc`/`reallocarray`, `mi_heap_destroy` vs `mi_heap_delete`, `mi_realpath`, and STL allocator wrappers.

Dependencies/integration: uses `testhelper.h`, public mimalloc headers, and C++ STL types when compiled as C++; several assertions tie directly to exposed constants like `MI_BLOCK_ALIGNMENT_MAX`.

Risks/study notes: some tests are intentionally brute-force and may be expensive; comments show past regressions (`#544`, `#574`, `#602`) and make this file a good map of API contracts users rely on.

## `sources/mold/third-party/mimalloc/test/test-stress.c`
Purpose: multi-threaded stress harness that simulates real workloads with varied allocation sizes, pointer transfers across threads, object retention, thread churn, optional heap walking, and sanitizer-scaled workloads.

Important symbols/configuration: tunables `THREADS`, `SCALE`, `ITER`, `allow_large_objects`, `use_one_size`, and `main_participates`; `custom_*` macros can switch between mimalloc and system malloc; transfer buffer uses `atomic_exchange_ptr`; `alloc_items` writes/checks a per-block cookie pattern.

Dependencies/integration: uses public mimalloc APIs for allocation, stats, abandoned-block visiting, and options; thread backends are split between Win32 and pthreads, with C/C++ atomics for pointer exchange.

Risks/study notes: not a benchmark despite timing-like structure; correctness depends on deterministic metadata pattern checks and realistic thread scheduling; this file stresses abandonment/reclaim logic in `segment.c` more directly than unit tests do.

## `sources/mold/third-party/mimalloc/test/test-wrong.c`
Purpose: intentionally-invalid program used to verify Valgrind/ASAN integration and error reporting.

Important symbols/configuration: optionally aliases mimalloc calls back to stdlib via `USE_STD_MALLOC`; performs invalid reads, uninitialized reads, overflow/underflow, double-free, use-after-free, and a leak.

Dependencies/integration: comments document how to build against mimalloc’s Valgrind/ASAN variants.

Risks/study notes: expected to trigger sanitizer findings; not a pass/fail functional test and should not be used in normal CI without harness expectations.

## `sources/mold/third-party/mimalloc/test/testhelper.h`
Purpose: tiny shared test harness for mimalloc C tests.

Important symbols/configuration: global counters `ok` and `failed`; `CHECK_BODY` wraps a single-pass `for` loop to provide scoped `result`; `print_test_summary()` returns the failure count for direct use as `main`’s exit code.

Dependencies/integration: used by `test-api.c` and `test-api-fill.c`.

Risks/study notes: globals make it process-local and non-thread-safe, but that is fine for these standalone tests; the macro style is compact but non-obvious on first read.

## `sources/mold/third-party/rust-demangle/Cargo.lock`
Purpose: locks the Rust test-harness dependency graph for the C demangler validation workspace.

Important symbols/configuration: pins `cc 1.0.73` and `rustc-demangle 0.1.21`; workspace package is `rust-demangle-c-test-harness`.

Dependencies/integration: supports reproducible Cargo builds for the Rust-side comparison harness.

Risks/study notes: no runtime logic here; version skew versus upstream `rustc-demangle` affects expected test behavior.

## `sources/mold/third-party/rust-demangle/Cargo.toml`
Purpose: defines a Cargo workspace whose only member/default member is `test-harness`.

Important symbols/configuration: minimal `[workspace]` stanza with `members` and `default-members`.

Dependencies/integration: makes the C demangler test harness build as a standalone Rust workspace.

Risks/study notes: intentionally tiny; all real build/test behavior lives in `test-harness`.

## `sources/mold/third-party/rust-demangle/rust-demangle.c`
Purpose: C implementation of a Rust symbol demangler supporting legacy (`_ZN...`) and v0 (`_R...`) mangling, with callback-based streaming output and heap-allocated string output.

Important symbols/configuration: `rust_demangler` carries parser state, output callback, mode flags, version, and lifetime depth; parsing helpers cover base-62 integers, identifiers, backrefs, const payloads, punycode, lifetimes, paths, types, and trait objects; public APIs are `rust_demangle_with_callback` and `rust_demangle`.

Dependencies/integration: depends only on `rust-demangle.h` and libc; Rust test harness compiles this C file and compares its output against `rustc-demangle`.

Risks/study notes: recursion depth and output-size limiting are notably absent, and tests mark some stack-overflow/size-limit cases as unsupported; many error paths rely on `errored` state rather than structured recovery, so malformed-symbol handling is a key review area.

## `sources/mold/third-party/rust-demangle/rust-demangle.h`
Purpose: public C header for the Rust demangler.

Important symbols/configuration: exposes `RUST_DEMANGLE_FLAG_VERBOSE`, `rust_demangle_with_callback`, and `rust_demangle`; wraps declarations in `extern "C"` for C++ consumers.

Dependencies/integration: included by the C implementation and by any embedding caller.

Risks/study notes: ownership contract is implicit from implementation: `rust_demangle` returns heap memory that callers must `free`.

## `sources/mold/third-party/rust-demangle/test-harness/Cargo.toml`
Purpose: defines the Rust crate that builds/tests the C demangler against Rust’s canonical `rustc-demangle`.

Important symbols/configuration: package metadata is minimal; `[lib]` disables doctests and lib tests; depends on `rustc-demangle` and build-depends on `cc`.

Dependencies/integration: this crate is the bridge between Cargo test infrastructure and the C source.

Risks/study notes: compatibility is intentionally pegged to a specific upstream crate version.

## `sources/mold/third-party/rust-demangle/test-harness/build.rs`
Purpose: compiles `../rust-demangle.c` into the Rust crate and wires Cargo rebuild triggers.

Important symbols/configuration: emits `cargo:rerun-if-changed` for the C file and header; `cc::Build` enforces C99, pedantic warnings, and `warnings_into_errors(true)`.

Dependencies/integration: central build glue between Cargo and the C implementation.

Risks/study notes: warning-as-error policy makes compiler-version differences visible quickly; useful for keeping the C port strict.

## `sources/mold/third-party/rust-demangle/test-harness/examples/check-csv-dataset.rs`
Purpose: auxiliary example that reads CSV datasets of mangled symbols and runs demangling for v0-related columns in both verbose and non-verbose modes.

Important symbols/configuration: expects the exact CSV header `legacy+generics,legacy,mw,mw+compression,v0,v0+compression`; for each row it skips the first four columns and validates the rest by formatting demangled output.

Dependencies/integration: uses `rust_demangle_c_test_harness::demangle`.

Risks/study notes: this is an example, not an automated test; it unwraps file and line parsing aggressively, so malformed datasets abort immediately.

## `sources/mold/third-party/rust-demangle/test-harness/src/lib.rs`
Purpose: Rust wrapper API that mirrors `rustc-demangle` while invoking the C demangler and asserting output equivalence.

Important symbols/configuration: `Demangle` stores both the original string and `rustc_demangle::Demangle`; `to_string_maybe_verbose` compares Rust and C outputs, allowing only unicode-escape normalization differences via `equal_modulo_unicode_escapes`; `demangle_via_c` FFI-calls `rust_demangle` and frees its returned buffer.

Dependencies/integration: binds directly to the C library and Rust’s `rustc-demangle`, making this crate an oracle-based differential test harness.

Risks/study notes: mismatches panic immediately, so this is stricter than snapshot testing; FFI assumes C allocator compatibility for `free(out)`.

## `sources/mold/third-party/rust-demangle/test-harness/tests/legacy.rs`
Purpose: legacy Rust mangling conformance tests copied from upstream `rustc-demangle`, adapted to run through the C-vs-Rust wrapper.

Important symbols/configuration: helper macros `t`, `t_err`, `t_nohash`; tests cover basic symbols, dollar escapes, OS X/Windows prefixes, trait impls, hash stripping, thinlto suffixes, invalid inputs, UTF-8 identifiers, and specific regressions.

Dependencies/integration: uses `try_demangle`/`demangle` from the harness crate.

Risks/study notes: comments say `#[should_panic]` was added where needed, but none are visible in this file; any mismatch here indicates semantic drift in legacy decoding.

## `sources/mold/third-party/rust-demangle/test-harness/tests/top_level.rs`
Purpose: higher-level regression suite, also copied from upstream, covering many of the same legacy behaviors plus explicit unsupported-limit cases.

Important symbols/configuration: includes ignored tests for recursion/output limits and a `#[should_panic]` test for size limiting that the C port does not yet implement.

Dependencies/integration: uses harness macros `assert_contains` and `assert_ends_with` in addition to normal demangle helpers.

Risks/study notes: this file documents current feature gaps of the C port very clearly; ignored/panicking tests are a map of missing hardening rather than ordinary failures.

## `sources/mold/third-party/rust-demangle/test-harness/tests/v0.rs`
Purpose: v0 mangling conformance suite copied from upstream `rustc-demangle`, focused on modern Rust symbol grammar.

Important symbols/configuration: macro families validate crate names, UTF-8 idents, closures, dyn traits, const generics, const strings/refs/arrays/tuples/ADTs, backreference explosion, ThinLTO suffixes, and extra symbol suffixes.

Dependencies/integration: all expectations route through the wrapper crate, so every passing case validates both Rust and C implementations.

Risks/study notes: ignored/unsupported tests again highlight missing recursion-limit enforcement in the C code; the “exponential explosion” case is especially relevant for parser complexity review.

## `sources/mold/third-party/tbb/.github/dependabot.yml`
Purpose: GitHub Dependabot configuration for oneTBB repository automation.

Important symbols/configuration: version `2`; weekly updates only for the `github-actions` ecosystem at repository root.

Dependencies/integration: affects GitHub automation metadata, not shipped binaries or library code.

Risks/study notes: narrow scope means third-party package dependencies outside Actions are not auto-updated here.

## `sources/mold/third-party/tbb/.github/issue_labeler.yml`
Purpose: maps PR template checkbox regexes to labels.

Important symbols/configuration: labels include `bug fix`, `enhancement`, `tests`, `infrastructure`, `documentation`, and `allocator`; regexes match `[x]`/`[X]` patterns.

Dependencies/integration: intended for a GitHub labeling workflow or bot that scans PR body text.

Risks/study notes: regex-based labeling depends on PR template wording remaining stable.

## `sources/mold/third-party/tbb/.github/labeler.yml`
Purpose: path-based labeler configuration.

Important symbols/configuration: assigns the `allocator` label when changed files match `src/tbbmalloc/**/*`, `src/tbbmalloc_proxy/**/*`, or `test/tbbmalloc/**/*`.

Dependencies/integration: complements issue-body labeling with file-pattern labeling.

Risks/study notes: scope is allocator-only; other subsystems need separate rules elsewhere.

## `sources/mold/third-party/tbb/.github/scripts/codespell.sh`
Purpose: CI helper script that runs `codespell` and filters out many known false positives before deciding failure.

Important symbols/configuration: skips `.github`; `IGNORE_COMMAND` is a large `sed` deletion pipeline keyed to file-specific/token-specific exemptions; exits `1` if any post-filter output remains.

Dependencies/integration: invoked from GitHub Actions CI.

Risks/study notes: heavy inline filtering is brittle and hard to maintain; backtick command substitution and unquoted expansions make the script functional but shell-style dated.

## `sources/mold/third-party/tbb/.github/workflows/ci.yml`
Purpose: main oneTBB GitHub Actions pipeline covering docs, codespell, copyright checks, Python module builds, cross-platform test matrices, and examples.

Important symbols/configuration: jobs span Linux/macOS/Windows with multiple compiler/C++ standard/build-type combinations; environment variables tune concurrency and `ctest` timeout; `pages` publishes docs on pushes to `master`; `copyright_check` edits diffed files to validate year ranges.

Dependencies/integration: drives the repository’s CI/release verification through CMake, `ctest`, Sphinx, apt/pip installs, and GitHub artifact/pages actions.

Risks/study notes: large matrix means CI behavior is a major integration contract; the `pages` job force-pushes `gh-pages` and amends commits, so it is operationally sensitive; this workflow is infrastructure-only but crucial for proving portability and packaging.
