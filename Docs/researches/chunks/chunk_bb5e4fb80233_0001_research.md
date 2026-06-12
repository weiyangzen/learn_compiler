# Chunk Research: chunk_bb5e4fb80233_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/aarch64-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3513 lines of the AArch64 GNU/Linux libstdc++ ABI baseline symbol list. It is data consumed by ABI comparison tooling, not executable C++ implementation. Every line in this range is a `FUNC:` entry, naming one exported function symbol plus its ELF symbol version, such as `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.35`, or `CXXABI_1.3.*`.

The file as a whole has 6149 lines, so this chunk covers the leading 57% of the baseline and stops mid-family inside new-ABI wide string replacement symbols.

## APIs And Symbol Families

The chunk exposes 3513 function symbols. No `OBJECT:`, `TLS:`, or other non-function symbol records appear in this range.

Major API families visible here:

- C++ ABI/runtime support: `__cxxabiv1` RTTI type-info classes, `std::type_info` helpers, `std::__exception_ptr::exception_ptr`, `bad_*` exception types, `nested_exception`, and transaction clones for exception operations.
- GNU extensions and debug support: `__gnu_cxx` atomics, pool allocators, `stdio_sync_filebuf`, verbose terminate/free resources, `__gnu_debug` safe iterator and safe sequence bookkeeping, and `__gnu_parallel::Settings`.
- Legacy COW strings and new `__cxx11` strings: old `std::string`/`std::wstring` manglings (`Ss`, `SbIw...`) and new ABI `std::__cxx11::basic_string<char/wchar_t>` const accessors, constructors, mutators, `string_view` conversions, `starts_with`, `ends_with`, `reserve`, and internals such as `_M_create`, `_M_mutate`, `_S_copy`, and `_S_move`.
- I/O and stream APIs: `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, file buffers, string buffers, string streams, fstreams, deprecated `strstream`, sentry objects, formatted/unformatted input-output, and wide-character counterparts.
- Locale and codecvt APIs: `locale`, locale implementation internals, `ctype`, `collate`, `codecvt`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, by-name facets, and caches for numeric, monetary, and time punctuation data.
- Filesystem APIs: `std::filesystem` and `std::filesystem::__cxx11` path operations, status/query functions, directory iterators, recursive directory iterators, errors, canonicalization, file operations, permissions, symlinks, and dual overloads for old/new string ABI paths.
- Concurrency and timing APIs: `thread`, `condition_variable`, `condition_variable_any`, `future` state internals, `this_thread::__sleep_for`, atomic futex helpers, clocks, and C++20 chrono timezone database APIs.
- PMR APIs: `std::pmr::memory_resource`, default resource accessors, synchronized/unsynchronized pool resources, and monotonic buffer resource operations.

Approximate counts by text match inside the chunk: 855 `__cxx11` symbols, 605 new-ABI `basic_string` symbols, 428 legacy string symbols, 740 stream-related symbols, 820 locale/codecvt-related symbols, 280 filesystem symbols, 49 thread/future/condition/atomic-futex symbols, 28 chrono symbols, 26 PMR symbols, 99 ABI/exception-related symbols, and 35 debug-mode symbols.

## Control Flow

There is no runtime control flow in this file. The operational flow is external and data-driven:

1. libstdc++ build/test tooling generates or reads exported symbols for the target shared library.
2. The ABI checker compares those actual exports against this baseline.
3. Each line is interpreted independently as a required exported function symbol with a required symbol-version binding.
4. Differences imply ABI additions, removals, or versioning regressions for the `aarch64-linux-gnu` target.

Ordering is nevertheless meaningful for maintenance because it is the normalized order produced by the ABI baseline generation pipeline. The chunk begins with namespace/module initializer-like symbols and transaction clones, proceeds through ABI/runtime, debug, locale/string/stream/filesystem families, and ends in the middle of new-ABI `std::__cxx11::basic_string<wchar_t>` mutating overloads.

## State And Data Model

The state represented here is ABI state, not program memory state:

- Symbol identity is the mangled C++ name after `FUNC:`.
- Symbol kind is fixed as function for all 3513 records.
- Version identity is the suffix after `@@` or `@`. Double-at marks the default version, while single-at marks a non-default compatibility version.
- Compatibility history is encoded by the mix of `GLIBCXX_3.4` through `GLIBCXX_3.4.35` and `CXXABI_1.3` through `CXXABI_1.3.17`.
- Dual ABI state is visible through old `std::string`/`std::wstring` symbols and new `std::__cxx11` symbols coexisting in the same target baseline.

Version distribution in this chunk is dominated by `GLIBCXX_3.4` with 1610 entries and `GLIBCXX_3.4.21` with 919 entries. Other notable counts include `GLIBCXX_3.4.26` with 368 entries, `GLIBCXX_3.4.35` with 53 entries, `GLIBCXX_3.4.9` with 51 entries, `CXXABI_1.3` with 48 entries, and `GLIBCXX_3.4.11`/`3.4.15` with 42 entries each.

## Dependencies

The baseline depends on GCC/libstdc++ symbol naming and versioning conventions:

- It assumes Itanium C++ ABI mangling on AArch64 GNU/Linux.
- It depends on libstdc++ version-script names such as `GLIBCXX_3.4.*` and libsupc++/C++ ABI version names such as `CXXABI_1.3.*`.
- It reflects target ABI choices for `aarch64-linux-gnu`, including `long`/pointer sizes, `wchar_t` ABI, `pthread_mutex_t` references, glibc FILE/locale structures, and Linux filesystem/thread/futex interfaces.
- It is tied to libstdc++ dual ABI support, so compatibility depends on both old COW-string symbols and new `std::__cxx11` symbols remaining versioned as listed.

## Risks

- Removing or renaming any line in this chunk can falsely approve or falsely reject ABI changes for AArch64 libstdc++.
- Changing `@@` default versions to single `@` compatibility versions, or vice versa, is a high-risk ABI change even when the mangled function name stays the same.
- The chunk contains many internal-looking exports (`_M_*`, `_S_*`, facet caches, filebuf internals, shared_ptr helpers). They are still part of the checked exported ABI once listed here.
- Dual ABI symbols are easy to confuse: old `Ss`/`SbIw...` string exports and new `std::__cxx11::basic_string` exports often expose similar operations under different manglings and version tags.
- Some symbols are compatibility aliases with multiple version entries, for example older and newer versions of stream/string helpers. Deduplicating by demangled name alone would lose ABI-version information.
- The file is generated/baseline data. Manual edits risk drifting from actual target library exports unless regenerated through the libstdc++ ABI tooling.

## Unresolved Cross-Chunk References

- Line 3513 ends at `std::__cxx11::basic_string<wchar_t>::replace(...)` overloads. The remaining wide-string replacement, reserve, mutation, constructor, assignment, and concatenation symbols continue in the next chunk starting at line 3514.
- Object symbols, vtables, typeinfo objects, iostream globals, locale ids, and later function families are outside this chunk and must be covered by subsequent chunks.
- This chunk references implementation families whose definitions live elsewhere in libstdc++ sources, including filesystem, locale facets, stream buffers, strings, threading, PMR, and C++ ABI runtime code. This baseline alone does not reveal implementations, only exported ABI commitments.
- Any merged per-file report should reconcile this chunk's function-only coverage with later chunks that may introduce non-function symbols and additional version-distribution data.
