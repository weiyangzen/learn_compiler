# Chunk Research: chunk_027083bd22f0_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/baseline_symbols.txt`  
Line range: 1-3513

## Scope and Role

This chunk is the first 3513 lines of the x86_64 GNU/Linux libstdc++ ABI baseline. It is generated data, not executable C++ source: every visible record is a `FUNC:` dynamic symbol entry with an ELF symbol-version suffix. The file is consumed by libstdc++'s ABI checking tests to compare the exported symbols from a newly built `libstdc++.so` against a known-good baseline for this target.

The visible range covers the beginning of the sorted function-symbol list through part of the `std::__cxx11::basic_string<wchar_t, ...>` export family. It does not include any `OBJECT:` or `TLS:` records; those begin later in the file. The range contains 3513 function records, while the full file has 6160 lines, so later chunks are required for the remaining functions and data symbols.

## Visible APIs and ABI Surface

- The first entries are C++20 module initializer symbols for `std` and `std.compat`, versioned `GLIBCXX_3.4.35`.
- Lines 3-71 list transactional-memory clone symbols for standard exception types such as `std::logic_error`, `std::runtime_error`, `std::bad_exception`, and `std::exception`, spanning `GLIBCXX_3.4.22` and `CXXABI_1.3.10`.
- Lines 72-101 expose C++ ABI RTTI type-info virtual destructor symbols under `__cxxabiv1`, including enum, array, class, pointer, function, single-inheritance, virtual-multiple-inheritance, fundamental, and pointer-to-member type-info classes.
- Early GLIBCXX support APIs include `__gnu_norm::_List_node_base`, `__gnu_debug` safe iterator/sequence/container helpers, `__gnu_parallel::_Settings`, `__gnu_cxx` atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` member functions, verbose termination support, and free-list/pool routines.
- The range includes many `std::basic_string<char, ...>` symbols from the old pre-C++11 ABI spelling (`Ss`) and the new `std::__cxx11::basic_string<char, ...>` ABI spelling. Covered operations include construction, destruction, assignment, append, insert, erase, replace, resize, reserve, capacity, indexing, iterators, `data`, `c_str`, comparison, find/rfind variants, starts/ends-with, and conversion to `basic_string_view`.
- The chunk includes visible exports for standard library subsystems beyond strings: `std::filesystem` paths and iterators, `std::chrono` timezone database/time-zone queries, `std::locale`, `std::ctype`, `std::num_get`, `std::num_put`, `std::moneypunct`, `std::messages`, `std::collate`, `std::codecvt`, and error category/code condition helpers.
- The range starts the `std::__cxx11::basic_string<wchar_t, ...>` non-const member family at line 3426 and ends at line 3513 in the middle of `replace` overload exports. The rest of this wide-string family is a cross-chunk continuation.

## Symbol Versions and State Encoded in the Data

- All visible records are exported function ABI commitments. The record prefix is `FUNC:` followed by the mangled symbol and its ELF version, usually with `@@` for the default version.
- The visible symbol-version set spans `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`.
- The largest visible version groups are `GLIBCXX_3.4` with 1584 entries, `GLIBCXX_3.4.21` with 919 entries, and `GLIBCXX_3.4.26` with 368 entries. These correspond respectively to long-standing exports, the C++11 ABI namespace transition, and later library facilities such as filesystem/string-view-related exports.
- This chunk also contains newer ABI additions, including `GLIBCXX_3.4.31`, `GLIBCXX_3.4.32`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35`, so it is not merely a historical baseline.
- At least one old string helper appears with a single `@GLIBCXX_3.4` non-default compatibility version adjacent to a newer default version: `std::basic_string<char, ...>::_M_check_length(...) const` has both a `GLIBCXX_3.4.5` default entry and a `GLIBCXX_3.4` compatibility entry in this chunk. This is important because ABI checks must preserve compatibility aliases, not just current default symbols.

## Control Flow

There is no runtime control flow in this file. The practical control flow is the ABI validation pipeline around it:

1. The `baseline_symbols` target points at the target-specific `config/abi/post/x86_64-linux-gnu/baseline_symbols.txt` file.
2. `scripts/extract_symvers` runs `readelf --symbols --wide` on the built shared library, filters dynamic non-local and non-undefined symbols, formats `FUNC`, `OBJECT`, and `TLS` records, sorts them, and writes the current symbol list.
3. The testsuite ABI driver builds `testsuite_abi_check.cc`, downloads the target baseline as `baseline_symbols.txt`, and compares the current extracted list with the baseline.
4. Any missing symbol, changed symbol size for object/TLS records, changed version tag, or unexpected exported symbol can become an ABI test failure depending on the checker rules.

Within this chunk, ordering is data-significant because the generated baseline is sorted. Moving entries by hand, dropping compatibility aliases, or changing version suffixes can affect deterministic comparisons even when the underlying symbol name still exists.

## Dependencies

- The baseline format depends on ELF dynamic symbol output from GNU `readelf` or the Solaris fallback parser in `extract_symvers.pl`.
- Symbol names depend on Itanium C++ ABI mangling, libstdc++ namespace/inline-namespace choices, and x86_64 GNU/Linux symbol version scripts.
- The `CXXABI_*` entries are tied to libsupc++/C++ runtime ABI support, including exception handling, RTTI, type-info classes, demangling, guard variables, and runtime helpers.
- The `GLIBCXX_*` entries are tied to libstdc++ implementation details as well as public APIs. Many exported symbols are internal-looking helpers (`_M_*`, `_S_*`, `_Rep`, `_Alloc_hider`) that are still ABI commitments once exported.
- The ABI checker depends on `sources/gcc/libstdc++-v3/testsuite/libstdc++-abi/abi.exp`, `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi_check.cc`, and `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi.cc` to interpret this generated data.

## Risks and Invariants

- This file is platform-specific. Symbols in this x86_64 Linux baseline should not be generalized to other libstdc++ targets with different object formats, enabled features, long-double modes, or version maps.
- Every visible line is an ABI promise. Removing, renaming, reversioning, or changing default-versus-compatibility status of a symbol can break old binaries or fail `make check-abi`.
- The chunk includes both old string ABI symbols and `std::__cxx11` string symbols. Confusing those families can hide regressions in dual-ABI support.
- Mangled names make overload distinctions non-obvious. Several entries demangle to similar constructors, destructors, assignment operators, and iterator overloads but differ by ABI-relevant parameter types, constness, constructor variant (`C1`/`C2`), or destructor variant (`D0`/`D1`/`D2`).
- Sorting and duplicate-looking entries are intentional. Constructor/destructor variants and version aliases can look redundant in demangled form but represent distinct exported ELF symbols.
- The range ends mid-family. Any summary or automated analysis that assumes the `std::__cxx11::basic_string<wchar_t, ...>` set is complete from this chunk alone will be wrong.

## Unresolved Cross-Chunk References

- Lines after 3513 continue the `std::__cxx11::basic_string<wchar_t, ...>` `replace` overload set and likely complete the wide-string member family.
- Later chunks contain `OBJECT:` and possible `TLS:` records, including vtables, typeinfo objects, locale facets, iostream globals, and other non-function ABI state not visible here.
- Full-file ABI conclusions require merging this chunk with the remaining 2647 lines to account for all exported functions and data symbols.
- This chunk does not show the source definitions for any exported symbol. Mapping entries back to implementation files requires cross-referencing libstdc++ headers, `.cc` sources, version scripts, and the generated shared library.
