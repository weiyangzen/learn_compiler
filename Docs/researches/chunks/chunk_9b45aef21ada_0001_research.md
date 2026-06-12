# Chunk Research: chunk_9b45aef21ada_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc-linux-gnu/baseline_symbols.txt`
Line range: 1-3455

## Scope

This chunk is the first 3,455 lines of the PowerPC GNU/Linux libstdc++ ABI baseline symbol list. It is not C++ source and has no executable statements; it is a generated or maintained ABI contract file consumed by libstdc++ ABI checking infrastructure. Every visible row is a `FUNC:` entry with an Itanium-mangled exported symbol and an ELF symbol-version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.26`, `@@CXXABI_1.3`, or `@@GLIBCXX_LDBL_3.4`.

The chunk starts at the beginning of the file with C++20 module initializer symbols and transactional-memory clone symbols, then covers CXXABI RTTI/exception support, debug-mode container helpers, string and stream APIs, filesystem APIs, locale facets, long-double I/O variants, iostream and stream buffer operations, polymorphic memory resources, chrono timezone symbols, and the beginning of `std::__cxx11::moneypunct` constructors.

## APIs And Symbols Covered

- All 3,455 visible records are exported function symbols; there are no object, TLS, data, or weak records in this range.
- Lines 1-71 list module initializer and transactional-memory clone symbols, including transaction clones for standard exception constructors, destructors, and `what()` methods.
- Lines 72-101 and later CXXABI entries cover RTTI type-info destructors, dynamic-cast/catch helpers, exception-pointer methods, and array-new exception destructors under `CXXABI_1.3*`.
- Lines 102-125 and 3345-3353 cover `std::_List_node_base`, `std::__norm::_List_node_base`, and debug-mode safe iterator/sequence helpers used by libstdc++ containers.
- Lines 126-181 cover GNU extension and support internals such as parallel settings, atomic add/exchange helpers, pool allocators, stdio-backed file buffers, verbose terminate handling, and free-list management.
- Lines 215-367 list old-ABI `std::basic_string<char>` and `std::basic_string<wchar_t>` const member APIs, including C++20 `starts_with` and `ends_with`, C++17 `basic_string_view` conversions, legacy copy-on-write representation helpers, iterator access, find/compare overloads, and historical dual-version aliases.
- Lines 368-425 and 1964-2165 cover `std::filesystem`, both old path/string ABI forms and `std::filesystem::__cxx11` forms. The visible APIs include path observers, lexical operations, status/query functions, copy/remove/rename/link helpers, directory iterator operations, recursive iterator operations, and `filesystem_error` constructors/destructors.
- Lines 428-523, 1086-1203, 1246-1450, 2178-2247, 2762-3007, and 3419-3455 cover locale, money, time, collate, message, numpunct, and by-name facet APIs for `char` and `wchar_t`, in both classic and `std::__cxx11` string ABIs.
- Lines 585-724 and other `GLIBCXX_LDBL_*` rows cover PowerPC long-double ABI variants under `std::__gnu_cxx_ldbl128`, especially `num_get`, `num_put`, `money_get`, and `money_put` overloads for `__float128`/long double formatting and parsing.
- Lines 1516-1810 and 2532-2648 cover narrow and wide `basic_istream`/`basic_ostream` extraction/insertion, sentry, seeking, getline/read/write, move construction, swap, and long-double insertion/extraction variants.
- Lines 1811-1953 cover old-ABI `std::string` mutating operations, representation helpers, constructors, assignment, replace/insert/append, reserve, and C++17 string-view wrapper helpers.
- Lines 2282-2761 and 2832-3265 cover `__basic_file`, file streams, string streams, string buffers, generic stream buffers, stream iterators, and deprecated `strstream` APIs.
- Lines 3192-3199, 3282-3285, 3295-3297, and 3410-3418 cover concurrency primitives: `condition_variable`, `condition_variable_any`, atomic futex wait/notify helpers, and `std::thread` lifecycle operations.
- Lines 3303-3328 cover C++17 `std::pmr` memory-resource entry points, default resource accessors, and monotonic/synchronized/unsynchronized pool-resource methods.
- Lines 3354-3367 cover `std::chrono` timezone database APIs, clock `now()` functions, and timezone-list iterator operations, including newer `GLIBCXX_3.4.31` and `GLIBCXX_3.4.35` symbols.

## Format And Version State

Each row has the effective schema:

```text
KIND:MANGLED_SYMBOL@@VERSION
KIND:MANGLED_SYMBOL@VERSION
```

`@@` marks the default version for a symbol, while single `@` rows preserve non-default historical versions. This chunk includes paired historical aliases for selected symbols, such as string representation helpers, stream `ignore`, `is_open`, iterator increment, and condition-variable `wait`.

The visible version distribution is dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with significant `GLIBCXX_3.4.26` coverage for filesystem, path, PMR, string-view, and C++17-era APIs. It also includes newer `GLIBCXX_3.4.29`, `.30`, `.31`, `.33`, `.34`, and `.35` additions, plus `GLIBCXX_LDBL_*` PowerPC long-double variants and `CXXABI_1.3*` runtime ABI entries.

## Control Flow

There is no runtime control flow in this file range. Its operational role is declarative:

- libstdc++ build/test tooling compares a newly built shared library's exported symbols against this baseline for the `powerpc-linux-gnu` ABI target.
- Symbol names and version tags are sorted/grouped as text, so the "flow" is the scan order used by baseline comparison tools and human reviewers.
- Compatibility semantics come from the ELF dynamic linker and libstdc++ version scripts, not from code in this file. A symbol listed here is expected to remain exported with the listed version for this target.

## State And Data Effects

- The chunk defines no variables and mutates no program state.
- Its state is ABI expectation state: the set of exported libstdc++/libsupc++ function symbols that must be present for this platform baseline.
- Removing or changing a line changes the compatibility contract checked by tests, even though it does not directly change compiled code.
- Adding a symbol here without a matching library export would cause ABI-check failure; removing a legitimate historical symbol could hide an ABI regression.
- Single-`@` and double-`@@` forms encode default-versus-compatibility symbol state and must not be normalized mechanically.

## Dependencies

- The mangled names depend on GCC/libstdc++ implementation namespaces, the Itanium C++ ABI mangling scheme, and target-specific type encodings such as PowerPC `unsigned int` sizes in signatures.
- Version tags depend on libstdc++ and libsupc++ version scripts, including `GLIBCXX_*`, `CXXABI_*`, and `GLIBCXX_LDBL_*` namespaces.
- Filesystem, PMR, chrono timezone, string-view, condition-variable, and C++20 string member rows depend on the corresponding libstdc++ source implementations and exported symbol maps outside this chunk.
- Long-double entries depend on PowerPC long-double ABI configuration; this is why `std::__gnu_cxx_ldbl128` and `GLIBCXX_LDBL_*` symbols appear in this platform-specific baseline.
- ABI tooling outside this file must parse the `FUNC:` prefix, mangled symbol spelling, and version suffix exactly.

## Risks And Invariants

- Text spelling is the primary invariant. A one-character change in a mangled name, namespace component, ABI tag, or version suffix changes the expected ABI.
- The chunk is target-specific. Symbols valid for PowerPC GNU/Linux may be wrong for other architectures, especially long-double and `GLIBCXX_LDBL_*` entries.
- Historical compatibility aliases using single `@` are high risk during automated edits because they look redundant beside default `@@` entries but encode older symbol versions.
- Some symbols expose internal implementation details (`_M_*`, `_Rep`, `__cxx11`, `__gnu_cxx_ldbl128`, `_V2`, `__norm`, debug-mode bases). They are still ABI-relevant once exported.
- The source range ends mid-family at `std::__cxx11::moneypunct<wchar_t, true>` constructors. Any family-level analysis must continue into the next chunk before drawing whole-file conclusions.
- Demangling is useful for review, but the baseline must preserve mangled names exactly; replacing rows with demangled names would make the file unusable.

## Unresolved Cross-Chunk References

- The remainder of `baseline_symbols.txt` after line 3455 is outside this chunk and likely contains the continuation of `std::__cxx11` locale facet symbols, variables/objects, typeinfo/vtables, and additional exported functions.
- The generated source or command that produced this baseline is not visible here; full provenance must be researched in libstdc++ ABI maintenance scripts and target configuration files.
- The corresponding version-script entries that define these symbols are outside this chunk, so this report cannot verify whether each row maps to a specific source object or linker map stanza.
- The ABI check consumer that reads `baseline_symbols.txt` is outside this range; parser details such as allowed sorting, duplicate handling, and demangling behavior must be confirmed elsewhere.
- Cross-target differences cannot be inferred from this chunk alone; comparison with other `config/abi/post/*/baseline_symbols.txt` files is needed to identify which entries are PowerPC-specific.
