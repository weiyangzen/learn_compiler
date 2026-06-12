# Chunk Research: chunk_63572d478c04_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/32/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the SPARC64 GNU/Linux 32-bit libstdc++ ABI baseline symbol manifest. It is generated/reference ABI data, not executable C++ source. The full file has 6,079 lines, so this chunk covers the leading function-symbol portion and stops inside a contiguous `std::__cxx11::basic_string<wchar_t>` overload group.

Every visible record in this range is a `FUNC:` entry. Each line names one exported C++ function symbol using Itanium ABI mangling and binds it to an ELF symbol version, for example `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@GLIBCXX_3.4.35`, or `@@CXXABI_1.3`. A double `@@` marks the default exported version. Any single `@` compatibility aliases in the range are ABI-significant and must not be normalized away.

## APIs And Symbol Families

The chunk exposes 3,513 expected function exports. No `OBJECT:`, TLS, typeinfo-object, vtable, or version-node marker records appear in this range.

Major API families visible in this chunk:

- C++20 module initializer symbols for `std` and `std.compat`, versioned at `GLIBCXX_3.4.35`.
- Transaction-memory clone symbols prefixed `_ZGTt`, including clones for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived exception constructors/destructors.
- C++ ABI runtime support under `__cxxabiv1`, including type-info class destructors and virtual helper methods for catch, upcast, dynamic cast, pointer catch, function-type checks, and pointer-type checks.
- GNU implementation namespaces: `__gnu_debug` safe iterator/sequence/unordered-container bookkeeping and error formatting, `__gnu_parallel::_Settings`, and `__gnu_cxx` atomics, pool allocator internals, `stdio_sync_filebuf`, verbose terminate handling, and free-list helpers.
- Legacy string ABI symbols for `std::string` and `std::wstring` mangled as `Ss` and `SbIw...`, including iterator access, capacity, search, compare, substring, append, insert, replace, constructors, destructors, and copy-on-write `_Rep` internals.
- New C++11 ABI strings under `std::__cxx11::basic_string<char>` and the first part of `std::__cxx11::basic_string<wchar_t>`, including small-string/internal allocation helpers, construction helpers, string-view wrappers, `starts_with`, `ends_with`, `reserve`, mutation, assignment, and replacement overloads.
- Stream and file APIs, including `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, `basic_filebuf`, fstreams, string buffers, string streams, sentry objects, seek/read/write/flush/putback operations, and deprecated `strstream` support.
- Locale and facet APIs, including `locale`, locale implementation helpers, `ctype`, `codecvt`, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, by-name facets, and internal locale cache types.
- Filesystem exports under both `std::filesystem` and `std::filesystem::__cxx11`, including path observers, path decomposition, directory iterators, recursive directory iterators, `filesystem_error`, status and file operations, canonicalization, copy, permissions, symlink, remove, rename, resize, current path, and space queries.
- Concurrency, time, random, and memory-resource exports, including thread/future/condition-variable internals, atomic futex helpers, clocks, chrono timezone database observers, `std::random_device`, `std::error_category`, and `std::pmr` memory-resource and pool-resource operations.

## Version Tags And ABI State

This range records historical ABI state through symbol-version tags. The visible distribution is dominated by:

- `GLIBCXX_3.4`: 1,610 entries.
- `GLIBCXX_3.4.21`: 919 entries, mostly dual-ABI C++11 string, stream, locale, and exception-related exports.
- `GLIBCXX_3.4.26`: 368 entries, including filesystem and string-view-era additions.
- `GLIBCXX_3.4.22`: 69 entries, including transaction clone and exception-family additions.
- `GLIBCXX_3.4.35`: 53 entries, including module initializer symbols, new string members, and newer debug iterator const overloads.
- `CXXABI_1.3`: 48 entries, with additional CXXABI nodes through `CXXABI_1.3.17`.

The state represented here is declarative ABI state: exact symbol spelling, symbol kind, version node, and default-versus-compatibility binding. For this `sparc64-linux-gnu/32` baseline, 32-bit target ABI details are visible in manglings that use `j` for 32-bit unsigned sizes in many string and stream signatures.

## Control Flow

There is no runtime control flow in this text file. The operational flow is external to the manifest:

1. The libstdc++ testsuite locates the target-specific baseline under `config/abi/post/sparc64-linux-gnu/32`.
2. `extract_symvers` extracts exported symbols and version bindings from the newly built `libstdc++.so`.
3. The `abi_check` utility compares the extracted current symbols against this `baseline_symbols.txt` data.
4. Missing, added, renamed, resized, or re-versioned symbols are reported as ABI drift unless a deliberate baseline update is made.

Within the file, ordering is still important for maintainability and stable generated diffs. Symbols are grouped by generated sort order over mangled names, so source-level families are spread across the chunk and can cross chunk boundaries.

## Dependencies

- Depends on GCC/libstdc++ ABI-check infrastructure, including `testsuite/libstdc++-abi/abi.exp`, `testsuite/Makefile.am` targets such as `baseline_symbols` and `new-abi-baseline`, and the `scripts/extract_symvers` pipeline.
- Depends on GNU ELF symbol versioning and libstdc++/libsupc++ version maps assigning `GLIBCXX_*`, `CXXABI_*`, and related version nodes.
- Depends on Itanium C++ ABI mangling as used by GCC for SPARC GNU/Linux targets.
- Depends on the SPARC64 GNU/Linux 32-bit target ABI: pointer and `size_t` widths, `wchar_t` ABI, calling conventions, vtable/RTTI layout choices, glibc `FILE`/locale interactions, and Linux filesystem/thread/futex interfaces.
- Depends on libstdc++ dual ABI policy. Legacy COW string exports and `std::__cxx11` exports coexist and must remain independently versioned.
- Source implementations for the represented symbols live outside this manifest in libstdc++ and libsupc++ string, stream, locale, filesystem, exception, RTTI, threading, PMR, and GNU extension sources.

## Risks

- Manual edits are high risk because the file is exact ABI reference data. A typo in the mangled name, `FUNC:` prefix, or version suffix can create false ABI failures or hide real ABI regressions.
- Changing `@` to `@@`, or the reverse, changes default-version semantics even when the mangled function name is unchanged.
- Internal-looking exports such as `_M_*`, `_S_*`, locale caches, debug iterator helpers, and allocator-pool helpers are still part of the checked dynamic ABI once listed here.
- Deduplicating demangled duplicates is unsafe. Constructors, destructors, overloads, old/new ABI variants, transaction clones, and compatibility-version aliases may look similar but encode distinct ABI commitments.
- Copying entries from another architecture baseline is unsafe. The `sparc64-linux-gnu/32` directory represents a 32-bit ABI variant under SPARC64, and manglings/object sizes/version coverage can diverge from both 64-bit SPARC and other 32-bit Linux targets.
- The chunk boundary splits the new-ABI wide-string `replace` overload sequence, so this chunk alone cannot validate complete `std::__cxx11::basic_string<wchar_t>` coverage.

## Unresolved Cross-Chunk References

- Line 3513 is `std::__cxx11::basic_string<wchar_t>::replace` with mutable wide-character iterators and a `wchar_t*` range. Lines 3514 and later continue the same wide-string replacement overload family, followed by reserve, mutation, constructors, assignment, concatenation, and later symbol groups.
- Later chunks are needed for all non-function ABI records in this file, including any exported objects, RTTI/typeinfo names, vtables, facet IDs, guard variables, and version-node markers.
- Whole-file version distribution and namespace coverage require merging this report with `chunk_7e22f8961128_0002`.
- Intentional placement of newer entries such as `GLIBCXX_3.4.35` and `CXXABI_1.3.17` depends on version-script context outside this baseline file.
