# Chunk Research: chunk_fcf9b60dcaa4_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the SPARC64 GNU/Linux libstdc++ ABI baseline symbol list. It is data, not executable code. Every line in this range is a `FUNC:` record containing one exported function symbol and an ELF symbol-version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, or `@@CXXABI_1.3`.

No `OBJECT:`, `TLS:`, comments, blank lines, or directives are visible in this range. The chunk is sorted by mangled symbol name and begins at the start of the file.

## APIs And Symbol Families

The visible API surface is a broad subset of exported libstdc++ and C++ ABI functions for the `sparc64-linux-gnu` configuration:

- Lines 1-2 expose C++ module initializer symbols for `std` and `std.compat`, versioned at `GLIBCXX_3.4.35`.
- Lines 3-71 expose transaction clone entries for exception APIs, including `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors. These use both `CXXABI_1.3.10` and `GLIBCXX_3.4.22`.
- Lines 72 onward include C++ ABI runtime type-info implementation functions under `__cxxabiv1`, including destructors and internal catch, upcast, dynamic-cast, pointer, function, class, and vmi type-info helpers.
- Early `__gnu_*` entries cover list node base operations, debug iterator and sequence infrastructure, parallel settings, pool allocator internals, atomic add/exchange helpers, stdio-backed filebuf helpers, verbose terminate support, and allocation pool/free-list methods.
- Legacy `std::basic_string` symbols using the old mangling aliases, especially `Ss`, cover const operations, mutating operations, constructors, destructors, and helper methods such as `_M_check_length`, `_M_mutate`, `_M_rep`, and `_Rep` internals.
- `std::filesystem` and `std::filesystem::__cxx11` entries include `filesystem_error`, directory iterator, recursive directory iterator, and `path` observers, comparisons, normalization, lexical relative/proximate operations, list internals, constructors, mutating operations, and helper functions.
- Locale and facet APIs are heavily represented: `std::locale`, `ctype`, `codecvt`, `collate`, `num_get`, `num_put`, `money_get`, `money_put`, `moneypunct`, and related `std::__cxx11` facet specializations for `char` and `wchar_t`.
- I/O stream APIs cover `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_filebuf`, `basic_ifstream`, `basic_ofstream`, `basic_fstream`, `basic_streambuf`, `basic_stringbuf`, `basic_stringstream`, and related `char`/`wchar_t` overload sets.
- C++20/23-era surfaces visible in this chunk include `std::chrono` time-zone database APIs, `std::chrono::_V2` clock symbols, `std::pmr` memory-resource APIs, `std::atomic_futex` support, `string_view` conversions, `starts_with`/`ends_with`, and recent `GLIBCXX_3.4.35` constructor/module/clock symbols.
- The chunk ends in the middle of the `std::__cxx11::basic_string<wchar_t, std::char_traits<wchar_t>, std::allocator<wchar_t>>` overload set, specifically after several `replace` overloads.

Version tags seen in this range include `CXXABI_1.3` through newer `CXXABI_1.3.17` variants, and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`. The largest visible groups are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_3.4.26`, matching the old baseline ABI, the C++11 ABI namespace transition, and later filesystem/string-view-era additions.

## Control Flow

There is no runtime control flow in this file. The practical control flow is in build/test tooling that consumes this baseline:

1. libstdc++ build or ABI-check tooling produces an actual exported symbol list for the configured target.
2. The actual symbol list is compared against this file.
3. Added, removed, renamed, re-versioned, or reclassified symbols are reported as ABI changes.

Within this chunk, ordering is significant because the baseline is a canonical text artifact. The consumer likely treats each line as an atomic symbol record with the format:

```text
FUNC:<mangled-symbol><version-suffix>
```

The chunk therefore behaves as a declarative allowlist/expectation set rather than as executable logic.

## State

The state represented here is the expected exported function-symbol ABI for libstdc++ on `sparc64-linux-gnu`. Each record stores:

- symbol kind: always `FUNC` in this chunk;
- mangled C++/ABI symbol name;
- symbol version namespace and version, for example `GLIBCXX_3.4.21` or `CXXABI_1.3`;
- in at least one visible case, a non-default version form using single `@` instead of default `@@`, e.g. a legacy `_M_check_length` entry around lines 311-312.

No in-memory state, global variables, mutable flags, or object definitions are declared in this chunk. Statefulness is implicit in ABI compatibility: deleting or changing one line changes the expected dynamic-linking contract for existing binaries.

## Dependencies

This baseline depends on multiple external and internal contracts:

- It is target-specific to `sparc64-linux-gnu`; pointer sizes, ABI calling conventions, wchar_t representation, and platform configuration affect which mangled names appear.
- It depends on GNU ELF symbol versioning conventions and the version-map policy for `GLIBCXX_*` and `CXXABI_*`.
- It depends on the Itanium C++ ABI mangling scheme used by GCC/libstdc++.
- It depends on libstdc++ implementation namespaces such as `std`, `std::__cxx11`, `std::filesystem::__cxx11`, `std::pmr`, `__gnu_cxx`, `__gnu_debug`, `__gnu_parallel`, `__gnu_norm`, and `__cxxabiv1`.
- It depends on generated or curated ABI baselines in sibling target directories for cross-target comparison, though this chunk alone does not reference them directly.
- It depends on surrounding chunks of the same file for the full exported-symbol contract; line 3513 is not a semantic stopping point.

## Risks

- Any accidental edit to a mangled symbol, `FUNC:` prefix, symbol version, or `@`/`@@` default-version marker can produce false ABI failures or hide real ABI regressions.
- Manual review is error-prone because many overloads differ by only one mangled type fragment, constness marker, constructor/destructor variant, ABI tag, or symbol version.
- The file includes both old ABI and `std::__cxx11` ABI surfaces. Conflating legacy `Ss`/`Sb` style symbols with `std::__cxx11::basic_string` symbols can lead to incorrect conclusions about duplicate APIs.
- Version drift is high risk for newer symbols such as `GLIBCXX_3.4.31` through `GLIBCXX_3.4.35`, where changing the version tag is an ABI policy change, not just a textual update.
- The chunk boundary splits a cohesive overload family. A checker or researcher working only on this chunk could mistakenly treat the visible `basic_string<wchar_t>::replace` entries as complete.
- Demangling is useful for understanding but must not replace the original mangled names in this file; the ABI checker consumes the exact mangled/versioned records.

## Unresolved Cross-Chunk References

- The `std::__cxx11::basic_string<wchar_t>` API family continues immediately after line 3513. Lines 3514 onward include additional `replace`, `reserve`, mutation helper, constructor, assignment, and related wide-string symbols.
- Object, vtable, typeinfo, guard, and other non-`FUNC` records are not visible in this chunk but are likely present later in the file and are required for the full per-file ABI picture.
- The file-level total is 6,143 lines, so this chunk covers only the first part of the target baseline.
- Symbol family summaries in this report should be merged with later chunk reports before drawing conclusions about complete coverage for filesystem, locale, stream, PMR, chrono, and string APIs.
