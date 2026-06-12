# Chunk Research: chunk_1c50362c8d5e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/32/baseline_symbols.txt`
Line range: 3431-6084

## Scope and Role

This chunk is the final 2,654-line slice of the s390x-linux-gnu 32-bit libstdc++ ABI baseline symbol list. It is reference data rather than executable source: each row records a symbol kind, optional object size, mangled symbol name, and exported symbol-version node. The slice starts inside the C++11 `std::__cxx11::basic_string<char>` export family, continues through `std::__cxx11::basic_string<wchar_t>`, locale facets, streams, free operators, exception/runtime support, allocator functions, long-double math aliases, and then switches from `FUNC` rows to `OBJECT` rows at line 4603.

Within this range there are 1,172 function rows and 1,482 object rows. Version usage is mixed: the chunk preserves the original `GLIBCXX_3.4` ABI, newer `GLIBCXX_3.4.21` C++11 ABI additions, `GLIBCXX_3.4.26` string-view/char8_t-related additions, long-double `GLIBCXX_LDBL_3.4` and `CXXABI_LDBL_1.3` variants, and C++ ABI runtime nodes from `CXXABI_1.3` through later minor nodes.

## Visible APIs and ABI Surface

- `std::__cxx11::basic_string<char>` rows at the start of the chunk cover constructors, destructor aliases, assignment, subscript, append, and operator-plus-equals symbols. The chunk begins at line 3431 after other `basic_string<char>` member functions have already appeared in the previous chunk, so this is not a complete family by itself.
- `std::__cxx11::basic_string<wchar_t>` rows cover allocation helpers, construction helpers, local-buffer access, copy helpers, shrink/reserve/resize/replace/insert/erase/push/pop operations, comparison, substring, assignment, iterators, and constructors/destructors. Most are versioned `GLIBCXX_3.4.21`, with allocator move helpers at `GLIBCXX_3.4.23` and string-view wrapper helpers at `GLIBCXX_3.4.26`.
- C++11 locale facet exports include `std::__cxx11::collate`, `messages`, `money_get`, `money_put`, `moneypunct`, `moneypunct_byname`, `numpunct`, and `time_get` specializations for narrow and wide character streams. These appear as constructors, virtual destructors, `use_facet`, `has_facet`, facet `id` objects, typeinfo, type names, guard variables, and vtables.
- Legacy locale, stream, and string ABI rows remain present for compatibility: old `std::basic_string`, `std::basic_stringbuf`, `std::basic_stringstream`, `basic_istringstream`, `basic_ostringstream`, `strstream`, streambuf/filebuf/fstream/iostream classes, old locale facets, and free insertion/extraction/operator+ overloads.
- Runtime ABI exports include `operator new`, `operator delete`, array allocation/deallocation variants, aligned allocation/deallocation variants, `__cxa_*` exception and guard routines, vector construction/destruction helpers, `__dynamic_cast`, `__gxx_personality_v0`, and pure/deleted virtual handlers.
- Object exports cover symbol version-marker objects, locale facet static `id` members, guard variables for those ids, `std::ios_base` flag constants, `std::numeric_limits<T>` static constants, standard stream globals, typeinfo objects (`_ZTI*`), type-name strings (`_ZTS*`), construction vtables (`_ZTT*`), and virtual tables (`_ZTV*`).
- The chunk contains 727 `__cxx11`-namespace rows, 56 `__gnu_cxx_ldbl128` rows, 458 `numeric_limits` rows, 271 typeinfo rows, 237 type-name rows, and 185 vtable rows.

## Control Flow and Data Ordering

There is no executable control flow in this chunk. The operational behavior is in the ABI-checking pipeline that consumes the file: libstdc++ build/test tooling compares an actually built shared library's exported dynamic symbols against this baseline for the configured target.

The visible ordering is significant as generated baseline data. The `FUNC` section continues from earlier chunks and ends at line 4602. The `OBJECT` section begins at line 4603 with zero-sized version-node sentinels such as `CXXABI_1.3` and `GLIBCXX_3.4`, then proceeds through object exports grouped mostly by recorded size and symbol-name sort order. Any generator or checker that assumes `FUNC` rows before `OBJECT` rows, or stable sorting by kind/size/name, depends on this shape.

Function rows encode callable ABI entry points: mangled C++ names generally use the `@@VERSION` default-version form, while several long-double math compatibility symbols use single-`@` version syntax such as `acosl@GLIBCXX_3.4.3`. Object rows encode exported data ABI: `OBJECT:<size>:<symbol>@@<version>` for normal symbols and `OBJECT:0:<version-node>` for version marker entries.

## State Captured by the Chunk

- The primary state is the platform ABI contract for 32-bit s390x libstdc++: symbol presence, symbol kind, exported object size, mangled name, and version node.
- C++11 dual-ABI state is visible through side-by-side old ABI and `std::__cxx11` symbols. `GLIBCXX_3.4.21` is the dominant newer version in the function set, while `GLIBCXX_3.4` remains dominant in object rows for legacy streams, facets, numeric limits, and RTTI.
- Locale facet initialization state is represented by exported `locale::id` objects and guard variables (`_ZGV...2idE`) for old ABI, C++11 ABI, and long-double facet variants.
- RTTI and polymorphic class layout state is represented by `_ZTI`, `_ZTS`, `_ZTV`, and `_ZTT` object rows. Recorded sizes such as 8-byte typeinfo pointers/objects, 52/60/64-byte vtables, and longer type-name strings are part of the ABI baseline for this 32-bit target.
- Numeric traits state is represented by `std::numeric_limits<T>` boolean and integer constants. One-byte constants cover boolean traits such as `is_signed`, `is_integer`, `has_infinity`, and related flags; four-byte constants cover integer-valued traits such as radix, digits, exponents, denorm style, and round style. `char8_t` (`Du`) entries are versioned `GLIBCXX_3.4.26`.
- Long double and IBM extended/128-bit floating compatibility state is visible through `GLIBCXX_LDBL_3.4`, `CXXABI_LDBL_1.3`, and `__gnu_cxx_ldbl128` locale facet rows.

## Dependencies

- This baseline depends on libstdc++ symbol-version scripts and build rules that assign `GLIBCXX_*`, `CXXABI_*`, `GLIBCXX_LDBL_*`, and `CXXABI_LDBL_*` nodes to exported symbols.
- The exact symbol set depends on the s390x GNU/Linux 32-bit ABI, including object sizes, pointer width, C++ ABI layout, long-double mode, exception ABI, and default symbol versions.
- The mangled names depend on the Itanium C++ ABI mangling scheme used by GCC for this target. Consumers normally compare these names directly, although demangling helps research.
- Many rows depend on libstdc++ implementation families outside this text file: `basic_string`, streams, locale facets, `numeric_limits`, `std::error_category`, futures, threads, atomics, exception support, allocation support, and libsupc++ runtime code.
- The chunk's content also depends on adjacent baseline chunks because line 3431 is not a semantic boundary. The previous chunk contains earlier members of the same `std::__cxx11::basic_string<char>` family, and the file-level baseline begins before this range with other function exports.

## Risks and Invariants

- Removing, renaming, resizing, or re-versioning any row in this chunk is an ABI break unless paired with an intentional baseline update for the target. Object-size changes are especially risky for RTTI/vtable/facet-id/numeric-limits rows.
- `std::__cxx11` and legacy symbols must coexist. Accidentally collapsing old `std::basic_string`/stream symbols into C++11 ABI symbols, or changing version nodes from `GLIBCXX_3.4` to `GLIBCXX_3.4.21`, would break binaries built against older libstdc++ ABIs.
- The version-node sentinel rows (`OBJECT:0:...`) are not ordinary exported C++ data objects. Parsers must treat them as baseline version markers, not as malformed object entries missing a symbol name.
- Single-`@` long-double math rows differ from the dominant `@@` default-version syntax. Tools that split only on `@@` can misclassify `acosl@GLIBCXX_3.4.3` and related entries.
- Object row sizes are target-specific. The same mangled RTTI or vtable name can have a different baseline size on a different architecture or ABI mode; this file should not be generalized to non-s390x or non-32-bit targets.
- Guard variable rows and locale facet `id` rows are coupled. A change to facet instantiation or initialization can alter both the public data object and its guard symbol.
- `GLIBCXX_3.4.26` additions in this range include string-view wrappers, `codecvt` `char8_t`/Unicode forms, and `numeric_limits<char8_t>`. Backporting or conditional compilation around these features can create subtle target-specific baseline drift.
- Vtable and typeinfo rows encode polymorphic ABI layout. Even if C++ source-level APIs appear unchanged, adding/removing virtual functions, changing inheritance, or changing key-function emission can affect these rows.

## Unresolved Cross-Chunk References

- The range begins mid-family for `std::__cxx11::basic_string<char>`. Earlier member functions, helpers, and possibly related free functions are in the previous chunk.
- File-level context before line 3431 is needed to know all function exports, all old-ABI string exports, and the exact transition into this chunk.
- This final chunk ends at the physical end of `baseline_symbols.txt`, so there is no later chunk for this file, but full interpretation still requires merging with prior chunks in source order.
- The baseline does not identify the source files that define each symbol. Mapping rows back to implementation requires cross-referencing libstdc++ headers, source files, symbol version maps, and generated ABI-check output.
- The chunk does not show the scripts that generated the baseline or the checker that consumes it. Parser behavior around `OBJECT:0` version markers and single-`@` symbols must be confirmed in the ABI tooling.
