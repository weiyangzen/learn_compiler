# Chunk Research: chunk_3abb482e8368_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390-linux-gnu/baseline_symbols.txt`
Line range: 1-3430

## Scope

This chunk is the first 3,430 lines of the s390 GNU/Linux libstdc++ ABI baseline symbol list. It is not executable C++ implementation; it is a target-specific ABI manifest used by libstdc++ ABI-check tooling to compare a built shared library's exported symbols against the expected baseline.

Every record in this range is a `FUNC:` entry. There are no `OBJECT:`, TLS, vtable-size, typeinfo-size, or version-node object rows in this chunk. Each line records a mangled Itanium C++ ABI function symbol and its ELF symbol version, using `@@` for the default exported version and single `@` for compatibility aliases.

The chunk begins with transactional-memory clones for standard exception operations and ends inside the new C++11 ABI `std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char>>` block at `push_back(char)`. Constructors, assignment operators, concatenation operators for that char string family, and the subsequent wide-string family continue after line 3430.

## APIs And Symbol Families

Visible ABI record format:

- `FUNC:<mangled-name>@@<version-node>` records a default exported function symbol.
- `FUNC:<mangled-name>@<version-node>` records a non-default compatibility symbol version. This chunk has 26 single-`@` compatibility entries, all for historical `GLIBCXX_3.4` aliases.

Major function families visible in this chunk:

- Transactional-memory clones: `_ZGTt...` exports for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors, destructors, and `what()` functions at `GLIBCXX_3.4.22` and `CXXABI_1.3.10`.
- C++ ABI runtime support: `__cxxabiv1` RTTI type-info class destructors and helper methods for class, pointer, function, array, enum, single-inheritance, virtual-multiple-inheritance, fundamental, and pointer-to-member type metadata.
- GNU extension and debug support: `__gnu_debug` safe iterator/sequence/unordered-container bookkeeping, `__gnu_parallel::_Settings`, `__gnu_cxx` atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` for `char` and `wchar_t`, verbose terminate handling, cleanup/free-list helpers, and normal/debug list node operations.
- Legacy string ABI: old COW `std::string` (`Ss`) and `std::basic_string<wchar_t>` (`SbIw...`) const and non-const operations, including find/compare, iterators, capacity, C-string/data access, append/assign/insert/replace, COW `_Rep` internals, and compatibility aliases.
- I/O and stream support: `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, file buffers, file streams, string buffers, string streams, deprecated strstreams, sentry objects, formatted extractors/inserters, unformatted input/output, seek/tell/sync, and narrow/wide variants.
- Locale and facet support: `locale`, locale implementation internals, `ctype`, `codecvt`, UTF conversion facets, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, by-name facets, and facet caches.
- Filesystem and system APIs: `std::filesystem` and `std::filesystem::__cxx11` path/status/directory/error exports, `std::error_code`, `std::error_category`, and related category helpers.
- Threading, timing, and PMR: `std::thread`, `std::this_thread::__sleep_for`, condition/future-related support visible by mangled family, `std::chrono` clocks, and `std::pmr` memory-resource and pool-resource exports at `GLIBCXX_3.4.26`.
- New C++11 string ABI: the chunk reaches the opening part of `std::__cxx11::basic_string<char, ...>` member functions, including internal allocation/mutation helpers, string-view wrapper helpers, iterators, element access, append/assign/insert/replace/reserve, and `push_back`.

## Versioning Surface

This range contains exactly 3,430 `FUNC` records. The largest visible version groups are:

- `GLIBCXX_3.4`: 1,610 records.
- `GLIBCXX_3.4.21`: 800 records, largely dual-ABI `std::__cxx11`, filesystem/string/stream/locale additions.
- `GLIBCXX_3.4.26`: 361 records, including PMR, filesystem, string-view-era helpers, and newer string/stream overloads.
- `GLIBCXX_LDBL_3.4`: 184 records, reflecting s390 long-double-sensitive stream, locale, numeric, and conversion exports.
- `GLIBCXX_3.4.22`: 69 records, including transactional-memory exception clones and related additions.
- `GLIBCXX_3.4.9`: 51 records and `CXXABI_1.3`: 48 records.
- Smaller groups include `GLIBCXX_3.4.10`, `3.4.11`, `3.4.14`, `3.4.15`, `3.4.17`, `3.4.18`, `3.4.19`, `3.4.20`, `3.4.23`, `3.4.25`, and CXXABI nodes through `CXXABI_1.3.11`.

The absence of newer nodes such as `GLIBCXX_3.4.35` in this chunk distinguishes this s390 baseline from newer target baselines in adjacent research reports.

## Control Flow

There is no runtime control flow in this text file. The relevant operational flow is the ABI-check pipeline:

1. libstdc++ tooling builds or inspects the s390 GNU/Linux shared library.
2. Exported dynamic symbols are extracted with their symbol kind and ELF version binding.
3. The extracted list is normalized into the same `FUNC:`/`OBJECT:` baseline format.
4. ABI comparison tooling reads this file line by line and checks that required exported symbols, names, and version nodes match.
5. Any missing, added, renamed, re-versioned, or default-version-changed symbol represents ABI drift unless intentionally accepted with a regenerated baseline.

Ordering is still meaningful even though the rows are declarative. The file is sorted/grouped by mangled symbol spelling and symbol kind rather than source module, so semantic API families can be split across distant ranges and chunk boundaries.

## State And Data Dependencies

- The state encoded by this chunk is the expected exported function ABI for `s390-linux-gnu`: symbol kind, exact mangled name, default or compatibility version marker, and version node.
- The target directory makes this baseline s390-specific. Mangled forms and version membership depend on this target's ABI choices for pointer and integer sizes, `wchar_t`, long double, glibc locale/FILE structures, threading primitives, and ELF symbol versioning.
- The list depends on the Itanium C++ ABI mangling used by GCC/libstdc++ for this target.
- It depends on libstdc++ and libsupc++ version scripts that assign `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes.
- It reflects libstdc++ dual ABI policy: legacy COW string symbols and new `std::__cxx11` symbols coexist and must remain separately exported when present.
- It includes internal-looking implementation exports such as `_M_*`, `_S_*`, facet caches, COW string `_Rep` helpers, filebuf internals, debug iterator state, and allocator-pool support. Once exported in the baseline, these are ABI state even if they are not user-facing source APIs.

## Risks And Invariants

- Exact text matters. A one-character mangling edit, prefix change, or version-node change can make ABI tests fail or can hide a real ABI regression.
- `@@` and `@` are not interchangeable. The 26 single-`@` compatibility aliases must not be normalized to default `@@` entries.
- Constructor/destructor forms (`C1`, `C2`, `D0`, `D1`, `D2`) and overloads that demangle similarly are distinct dynamic symbols and must not be deduplicated by display name.
- The dual string ABI is easy to misread: old `Ss`/`SbIw...` COW strings and new `std::__cxx11::basic_string` exports represent related source-level operations but separate ABI commitments.
- `GLIBCXX_LDBL_*` entries are especially target-sensitive. Copying version distributions or long-double-related rows from another architecture baseline would be unsafe for s390.
- The chunk is function-only. Later object entries, if present in this file, may carry size-sensitive ABI state that cannot be inferred from this chunk.
- Manual editing is high risk because this is generated/reference data. Changes should normally follow from libstdc++ ABI tooling and version-script review, not local reshuffling.

## Unresolved Cross-Chunk References

- The `std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char>>` function family continues immediately after line 3430 with constructors, destructor, assignment, indexing, and concatenation exports.
- The `std::__cxx11::basic_string<wchar_t, ...>` block begins after the char-string continuation and is outside this assigned range.
- Later chunks are needed to determine whether this s390 baseline contains `OBJECT:` entries for RTTI, vtables, facet IDs, iostream globals, version-node markers, and object sizes.
- Source implementations for every exported symbol live elsewhere in libstdc++-v3 and libsupc++; this baseline records ABI obligations but not function bodies.
- The version scripts and ABI-check scripts that define and consume `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes are outside this chunk.
