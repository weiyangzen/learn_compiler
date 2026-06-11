## `sources/binutils-gdb/libbacktrace/mmap.c`
- Purpose: async-signal-friendly allocator for libbacktrace using anonymous `mmap`, plus growable-vector helpers built on that allocator.
- Important symbols: `backtrace_alloc`, `backtrace_free`, `backtrace_vector_grow`, `backtrace_vector_finish`, `backtrace_vector_release`, and internal freelist node `backtrace_freelist_struct`.
- Key behavior: tries a lock-protected freelist first; falls back to page-sized `mmap`; rounds allocations to 8-byte alignment; large page-aligned frees may go to `munmap`, otherwise memory is recycled or intentionally leaked.
- Dependencies: `getpagesize`, `mmap`, `munmap`, GCC `__sync_*` atomics, `backtrace_state` fields such as `threaded`, `lock_alloc`, and `freelist`.
- Integration role: foundational allocator for state creation, debug-info loading, symbol tables, and vector-style builders elsewhere in libbacktrace.
- Risks: assumes 8-byte alignment is sufficient; freelist is capped at 16 entries and may leak by design; lock acquisition failure in threaded mode also leaks; `backtrace_vector_grow` frees old storage using `vec->size + vec->alc`, so callers must preserve those invariants carefully.
- Study notes: this file is central to libbacktrace’s “avoid malloc in signal context” design.

## `sources/binutils-gdb/libbacktrace/mmapio.c`
- Purpose: file-view implementation backed by `mmap` when available.
- Important symbols: `backtrace_get_view`, `backtrace_release_view`.
- Key behavior: maps a file region by page-aligning `offset`, extending `size` to cover the full pages, and exposing both the true data pointer (`view->data`) and mapping base (`view->base`).
- Dependencies: `mmap`, `munmap`, `getpagesize`, `backtrace_view`, error callback API.
- Integration role: shared low-level I/O path used by object-format loaders such as PE/COFF and XCOFF readers.
- Risks: explicit size truncation guard only checks `uint64_t -> size_t`; callers must pass correct offsets/sizes; `munmap` failure is only reported, not recovered.
- Study notes: contrasts with `read.c`, which implements the same abstraction without memory mapping.

## `sources/binutils-gdb/libbacktrace/mtest.c`
- Purpose: regression test for minidebuginfo handling, especially symbol-only backtraces from `.gnu_debugdata`.
- Important symbols: `callback_mtest`, `test1`/`f2`/`f3`, `test3`/`f22`/`f23`, `test5`, global `addrs`, global `state`.
- Key behavior: verifies `backtrace_full` and `backtrace_simple` capture frames, then falls back to `backtrace_syminfo` when `function` names are absent, which is expected for minidebug-only data.
- Dependencies: public libbacktrace APIs, `BACKTRACE_SUPPORTED`, `BACKTRACE_SUPPORTS_DATA`, helpers from `testlib.h`.
- Integration role: ensures degraded-symbol environments still provide usable function names and data-symbol lookup.
- Risks: some diagnostics print `all[0].function` in checks for frames 1 and 2, so failure text can misreport the actual bad frame; test expectations depend on non-tailcall, non-inlined codegen.
- Study notes: useful for understanding intended fallback from file/line lookup to symbol-table lookup.

## `sources/binutils-gdb/libbacktrace/nounwind.c`
- Purpose: stub implementation used when no unwind library is available.
- Important symbols: `backtrace_full`, `backtrace_simple`.
- Key behavior: both functions immediately invoke `error_callback` with a fixed message and return `0`.
- Dependencies: only the public callback types and `backtrace_state` placeholder argument.
- Integration role: feature-disabled backend selected at build time to preserve API shape without stack unwinding support.
- Risks: return value `0` is the same success-like value many callers expect, so callers must rely on error callbacks or missing frames to distinguish this case.
- Study notes: this is the simplest portability fallback in the stack-tracing layer.

## `sources/binutils-gdb/libbacktrace/pecoff.c`
- Purpose: PE/COFF executable reader that extracts DWARF sections and COFF symbols for file/line and syminfo lookups.
- Important symbols: PE/COFF header structs, `debug_section_names`, `coff_initialize_syminfo`, `coff_syminfo`, `coff_add`, `backtrace_initialize`, dummy callbacks `coff_nodebug`/`coff_nosyms`.
- Key behavior: validates DOS+PE headers, maps section/symbol/string tables, collects DWARF sections by name, builds a sorted function-symbol table, and registers symbol/fileline handlers in `backtrace_state`.
- Dependencies: `backtrace_get_view`/`backtrace_release_view`, `backtrace_alloc/free`, `backtrace_qsort`, `backtrace_dwarf_add`, `backtrace_close`, optional `GetModuleHandle` on Windows.
- Integration role: one of the object-format-specific initialization backends; it populates shared state used later by `backtrace_full` and `backtrace_syminfo`.
- Risks: assumes native endianness for on-disk words; only function symbols are indexed; data symbols are intentionally skipped; some lifetime assumptions depend on never releasing mapped debug views after registration.
- Study notes: the split between DWARF file/line data and COFF symbol-table syminfo is important; this backend supports “symbols only”, “DWARF only”, or both.

## `sources/binutils-gdb/libbacktrace/posix.c`
- Purpose: POSIX file open/close helpers for libbacktrace.
- Important symbols: `backtrace_open`, `backtrace_close`.
- Key behavior: opens read-only with `O_BINARY`/`O_CLOEXEC` portability fallbacks, optionally treats `ENOENT` and `EACCES` as “does not exist”, and best-effort sets `FD_CLOEXEC` via `fcntl`.
- Dependencies: `open`, `close`, optional `fcntl`, error callback API.
- Integration role: common file-descriptor entry point for executable/shared-object readers.
- Risks: intentionally conflates permission denial with absence in one mode; `fcntl` failure is ignored.
- Study notes: small but policy-relevant wrapper because object loaders use its `does_not_exist` semantics.

## `sources/binutils-gdb/libbacktrace/print.c`
- Purpose: convenience API to print the current backtrace to a `FILE *`.
- Important symbols: `struct print_data`, `print_callback`, local `error_callback`, `backtrace_print`.
- Key behavior: wraps `backtrace_full`, skips one extra frame to omit `backtrace_print` itself, and renders `pc`, `function`, `filename`, and `lineno` with `???` fallbacks.
- Dependencies: stdio, `strerror`, `backtrace_full`, `backtrace_state->filename`.
- Integration role: user-facing diagnostic helper built atop the general callback API.
- Risks: formatting is fixed and simple; errors are printed to `stderr`, not the target stream; no attempt at async-signal safety.
- Study notes: demonstrates intended public consumption of `backtrace_full`.

## `sources/binutils-gdb/libbacktrace/read.c`
- Purpose: fallback file-view implementation for systems without `mmap`.
- Important symbols: `backtrace_get_view`, `backtrace_release_view`.
- Key behavior: seeks to `offset`, allocates a buffer with `backtrace_alloc`, reads until `size` bytes are filled, and frees on short read or error.
- Dependencies: `lseek`, `read`, allocator functions from `mmap.c`, `backtrace_view`.
- Integration role: same abstraction as `mmapio.c`, but with explicit buffered reads.
- Risks: read loop appears to call `read(descriptor, view->base, size - got)` without advancing the destination pointer, so repeated partial reads overwrite the start of the buffer; error paths use raw `free(view->base)` instead of `backtrace_free`, which is inconsistent with allocation source.
- Study notes: this file is worth extra scrutiny because its buffer management differs from the rest of libbacktrace’s allocator discipline.

## `sources/binutils-gdb/libbacktrace/simple.c`
- Purpose: implementation of `backtrace_simple` using the unwind library.
- Important symbols: `struct backtrace_simple_data`, `simple_unwind`, `backtrace_simple`.
- Key behavior: walks frames with `_Unwind_Backtrace`, skips requested frames plus itself, normalizes PC by subtracting 1 when the IP is after the call instruction, and stops early if the user callback returns nonzero.
- Dependencies: `unwind.h`, `_Unwind_GetIP` / `_Unwind_GetIPInfo`, public callback types.
- Integration role: lightweight stack-walk path that collects PCs only, leaving symbol/fileline resolution to callers.
- Risks: relies on unwind semantics and instruction-pointer adjustment conventions; `state` and `error_callback` are stored in the struct but unused here.
- Study notes: compare with `nounwind.c` to see the feature-disabled alternative.

## `sources/binutils-gdb/libbacktrace/sort.c`
- Purpose: custom in-place sort used to avoid allocator use in contexts like signal handlers.
- Important symbols: `swap`, `backtrace_qsort`.
- Key behavior: quicksort-style partitioning around the middle element, with tail-recursion elimination by always recursing into the smaller partition.
- Dependencies: only callback comparator and raw byte swapping.
- Integration role: shared utility for sorting symbol tables and other lookup structures in object-format readers.
- Risks: not stable; worst-case quicksort behavior is still possible; bytewise swap can be expensive for large elements.
- Study notes: the “recurse smaller, iterate larger” pattern is the key stack-depth safeguard.

## `sources/binutils-gdb/libbacktrace/state.c`
- Purpose: constructor for `backtrace_state`.
- Important symbols: `backtrace_create_state`.
- Key behavior: rejects threaded mode when sync builtins are unavailable, zero-initializes a temporary state, sets `filename` and `threaded`, then allocates the real state via `backtrace_alloc`.
- Dependencies: `backtrace-supported.h`, `backtrace_alloc`, compile-time `HAVE_SYNC_FUNCTIONS`.
- Integration role: root initialization entry point every test and public consumer calls before backtrace operations.
- Risks: allocation uses a stack-local partially initialized state, so `backtrace_alloc` must tolerate that restricted setup; no later initialization is done here beyond copying `init_state`.
- Study notes: actual lazy population of fileline/syminfo data happens elsewhere, not in the constructor.

## `sources/binutils-gdb/libbacktrace/stest.c`
- Purpose: unit test for `backtrace_qsort`.
- Important symbols: `struct test`, static `tests[]`, `compare`, `main`.
- Key behavior: copies each input array, sorts it with `backtrace_qsort`, and byte-compares against expected output.
- Dependencies: `backtrace_qsort`, stdio/string/stdlib.
- Integration role: validates the allocator-free sort helper independently of symbol-table consumers.
- Risks: tests only small integer arrays and comparator `*ai - *bi`; no adversarial comparator or large-element coverage.
- Study notes: good minimal spec for sort correctness, not for performance or stability.

## `sources/binutils-gdb/libbacktrace/test_format.c`
- Purpose: placeholder test for externally visible libbacktrace interfaces.
- Important symbols: `main`, global `state` from `testlib`.
- Key behavior: only creates a `backtrace_state` and exits based on `failures`, without exercising more API surface in the visible code.
- Dependencies: `filenames.h`, `backtrace-supported.h`, `testlib.h`.
- Integration role: likely build/link smoke test ensuring headers and exported interfaces compile together.
- Risks: no substantive runtime assertions in the visible file.
- Study notes: despite the comment, the prompt shows only initialization coverage.

## `sources/binutils-gdb/libbacktrace/testlib.c`
- Purpose: shared test helpers and global test state for libbacktrace test programs.
- Important symbols: globals `state` and `failures`, `base`, `check`, callbacks `callback_one/two/three`, error callbacks, `error_callback_create`.
- Key behavior: duplicates callback outputs with `strdup`, records failures centrally, compares expected file/line/function tuples, and aborts the process on state-creation failure.
- Dependencies: `filenames.h` for `IS_DIR_SEPARATOR`, public callback signatures from `backtrace.h`.
- Integration role: common harness layer used by `mtest`, `ttest`, compression tests, and others.
- Risks: duplicated strings are not freed in visible tests; intended for short-lived test binaries only.
- Study notes: `check` encodes expected semantics for `backtrace_full` results.

## `sources/binutils-gdb/libbacktrace/testlib.h`
- Purpose: declarations and shared data structures for the libbacktrace test suite.
- Important symbols: portability macros for `__attribute__` and `ATTRIBUTE_UNUSED`, structs `info`, `bdata`, `sdata`, `symdata`, and externs for shared helpers/globals.
- Dependencies: assumes GCC-style version macros and `uintptr_t` from included headers in translation units.
- Integration role: keeps callback payload layouts consistent across multiple standalone test programs.
- Risks: fallback `__attribute__(x)` removal can change codegen-sensitive tests; some tests explicitly depend on attributes like `noinline`.
- Study notes: read alongside `testlib.c`; together they define the testing contract.

## `sources/binutils-gdb/libbacktrace/ttest.c`
- Purpose: multithreaded regression test for `backtrace_full`.
- Important symbols: `test1_thread`, `f2`, `f3`, `THREAD_COUNT`, `test1`, `main`.
- Key behavior: spawns 10 pthreads, each performing a backtrace through noinline frames, then joins and aggregates per-thread failure counts.
- Dependencies: `pthread`, `BACKTRACE_SUPPORTS_THREADS`, shared callbacks from `testlib`.
- Integration role: validates the thread-safe paths in allocator/state/symbol lookup code, especially atomic registration and lock use.
- Risks: assumes deterministic enough frame layout under threaded execution; skips all coverage when thread support is disabled.
- Study notes: useful companion to `mmap.c` and object-reader code that branches on `state->threaded`.

## `sources/binutils-gdb/libbacktrace/unittest.c`
- Purpose: targeted unit test for `backtrace_vector_release`.
- Important symbols: local `error_callback`, `test1`, `main`, global `count`.
- Key behavior: grows a vector, manually normalizes `vec.alc`/`vec.size` to simulate zero live bytes, then checks that releasing extra capacity succeeds without errors and nulls `vec.base`.
- Dependencies: `internal.h` for `backtrace_vector`, public state creation, `testlib` globals.
- Integration role: exercises one subtle vector invariant used by object readers that build tables incrementally.
- Risks: only tests the `size == 0` case; manipulates vector internals directly rather than through a full public workflow.
- Study notes: confirms the contract encoded in `mmap.c`’s `backtrace_vector_release`.

## `sources/binutils-gdb/libbacktrace/unknown.c`
- Purpose: fallback backend when configure-time logic does not recognize the executable file format.
- Important symbols: `unknown_fileline`, `backtrace_initialize`.
- Key behavior: `backtrace_initialize` installs a trivial fileline function; that function simply calls the user callback with `NULL` file/function and line `0`.
- Dependencies: `fileline` type and `backtrace_state` fields.
- Integration role: last-resort initializer preserving API behavior when format-specific readers are unavailable.
- Risks: `backtrace_initialize` marks success even though no real debug resolution exists.
- Study notes: unlike `nounwind.c`, this affects symbol/fileline resolution, not stack walking itself.

## `sources/binutils-gdb/libbacktrace/xcoff.c`
- Purpose: XCOFF/AIX backend for symbol and file/line resolution, with both DWARF and native line-number support.
- Important symbols: many on-disk structs for XCOFF and AIX archives, `xcoff_initialize_syminfo`, `xcoff_initialize_fileline`, `xcoff_lookup_pc`, `xcoff_fileline`, `xcoff_add`, `xcoff_add_shared_libs`, `backtrace_initialize`.
- Key behavior: parses executable or shared-object XCOFF headers, computes load bias, builds sorted symbol tables, optionally builds native function/line/include mappings from line-number entries, and prefers DWARF when present.
- Dependencies: `backtrace_get_view`, `backtrace_alloc/free`, `backtrace_qsort`, `backtrace_vector_*`, `backtrace_dwarf_add`, `backtrace_open/close`, optional AIX `loadquery`.
- Integration role: the most elaborate format backend in this subset; it also extends lookups to shared libraries on AIX when loader data is available.
- Risks: many packed-format assumptions; heavy reliance on correct auxiliary-symbol interpretation; some string names are duplicated with `strdup` and become permanent process data; multiple fallback modes make behavior subtle.
- Study notes: the native XCOFF line-number path is distinct from DWARF and worth studying separately; it uses sorted vectors and `bsearch` much like the syminfo path.

## `sources/binutils-gdb/libbacktrace/xztest.c`
- Purpose: tests and benchmarks the internal LZMA/XZ decompressor.
- Important symbols: `struct lzma_test`, `test_samples`, `test_large`, `average_time`, `error_callback_compress`.
- Key behavior: validates several hand-coded compressed samples via `backtrace_uncompress_lzma`; when `liblzma` is available, compresses a large text file, verifies round-trip decoding, and compares timing against liblzma.
- Dependencies: optional `<lzma.h>`, `clock_gettime`, `SRCDIR`, `backtrace_uncompress_lzma`, `backtrace_free`.
- Integration role: regression and performance sanity check for libbacktrace’s bundled LZMA decoder used by compressed debug data.
- Risks: benchmark path depends on an external sample text file and optional library; failure cleanup uses plain `free` for buffers allocated by libc and `backtrace_free` for buffers from libbacktrace.
- Study notes: the hand-coded samples are the clearest compact spec for decoder expectations.

## `sources/binutils-gdb/libbacktrace/zstdtest.c`
- Purpose: tests and benchmarks the internal Zstandard decompressor.
- Important symbols: `struct zstd_test`, `test_samples`, `test_large`, `average_time`.
- Key behavior: checks hand-coded compressed payloads with `backtrace_uncompress_zstd`; if `HAVE_ZSTD`, compresses a large file with libzstd, verifies decoding, and compares timing to `ZSTD_decompress`.
- Dependencies: optional `<zstd.h>`, `clock_gettime`, `SRCDIR`, internal decompressor API.
- Integration role: validates support for zstd-compressed debug sections or payloads handled by libbacktrace.
- Risks: fixed-size destination buffers mean callers must already know expected uncompressed size; performance numbers depend on platform clock source and optional corpus file.
- Study notes: unlike zlib/LZMA tests, the API here writes into caller-provided output rather than allocating it.

## `sources/binutils-gdb/libbacktrace/ztest.c`
- Purpose: tests and benchmarks the internal zlib-based `.zdebug` inflate path.
- Important symbols: `struct zlib_test`, `test_samples`, `test_large`, `average_time`.
- Key behavior: synthesizes the `ZLIB`+8-byte-size header expected by `backtrace_uncompress_zdebug`, verifies round-trip decompression for sample payloads, and benchmarks against system zlib when available.
- Dependencies: optional `<zlib.h>`, `backtrace_uncompress_zdebug`, `backtrace_free`, `clock_gettime`.
- Integration role: exercises decompression used for compressed debug sections in some binaries.
- Risks: benchmark/setup logic depends on external sample text file; buffer ownership differs between caller-allocated and allocator-returned paths, so understanding which API variant is in use matters.
- Study notes: the artificial header construction here documents the expected on-input framing better than comments elsewhere.

## `sources/binutils-gdb/libctf/Makefile.am`
- Purpose: Automake build script for `libctf`, including library variants, test harness wiring, and install policy.
- Important configuration: `ACLOCAL_AMFLAGS`, `AUTOMAKE_OPTIONS`, `INSTALL_LIBBFD` conditional, `ZLIB`/`ZLIBINC`, `AM_CPPFLAGS`, `AM_CFLAGS`, `libctf_nobfd_la_*`, `libctf_la_*`, `NEED_CTF_QSORT_R`, `check-DEJAGNU`.
- Key behavior: builds both `libctf.la` and `libctf-nobfd.la`; conditionally installs headers/libraries; links zlib and `@CTF_LIBADD@`; adds `ctf-open-bfd.c` only to the BFD-enabled library; sets up DejaGNU test execution with target-aware compiler selection.
- Dependencies: Autotools substitutions (`@...@`), sibling `bfd` and `include` directories, zlib configuration, DejaGNU/Expect tooling.
- Integration role: defines how `libctf` is built relative to binutils-gdb, especially the split between standalone and BFD-linked variants.
- Risks: build behavior is highly configuration-sensitive; `@CTF_LIBADD@` ordering is intentionally duplicated to avoid wrong `libiberty` resolution; test execution depends on environment variables and tool availability.
- Study notes: this file is the best visible summary of libctf source composition and packaging boundaries in this subset.
