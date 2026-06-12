# Chunk Research: chunk_6fd33f250841_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/32/baseline_symbols.txt`
Line range: 3456-6399

## Scope

This chunk is part of a generated libstdc++ ABI baseline for the 32-bit multilib of the `powerpc64-linux-gnu` target. It is not executable source code. Each line records an exported function or object symbol, its ABI-visible size for object rows, and the symbol version node that the ABI checker expects from a matching `libstdc++.so`/`libsupc++.so` build.

The requested range contains 2,944 symbol rows: 1,432 `FUNC` entries and 1,512 `OBJECT` entries. It starts in the tail of `std::__cxx11::moneypunct<wchar_t, true>` destructor exports, then covers large blocks of `std::__cxx11::basic_string`, locale facets, string streams, classic `std::` locale/IO symbols, C++ ABI runtime functions, allocator/new/delete entry points, math long-double compatibility exports, and finally many typeinfo/vtable/static-data object rows.

## APIs And ABI Surface

- `FUNC:<mangled>@@<version>` rows define exported function symbols that must remain available at the named version. A few compatibility rows use single `@` version syntax, such as several long-double math aliases.
- `OBJECT:<size>:<mangled>@@<version>` rows define exported data symbols and their ABI-visible size. The size field matters for data layout compatibility on this 32-bit ABI.
- The dominant versions in this range are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`; newer additions visible here reach `GLIBCXX_3.4.35`. C++ ABI exports include `CXXABI_1.3` through later version nodes, `CXXABI_TM_1`, and long-double-specific `CXXABI_LDBL_1.3`/`GLIBCXX_LDBL_*` nodes.
- The first major API family is the C++11 ABI namespace `std::__cxx11`: `basic_string<char>` and `basic_string<wchar_t>` constructors, destructors, assignment, append/insert/replace/erase, iterator overloads, allocator helpers, internal mutation/allocation helpers, `string_view` bridge helpers, `data()`, `reserve()`, and newer default-construction or construction helper symbols.
- Locale and iostream API families include `std::__cxx11` and classic `std::` collate, messages, numpunct, time_get, money_get, money_put, moneypunct, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for both narrow and wide character types.
- Runtime/support APIs include `std::ios_base`, `std::basic_ios`, exception classes, `std::to_chars`/`std::from_chars` floating overloads, formatting helpers, wait/notify helpers, red-black tree/list internals, stream insertion/extraction helpers, facet access helpers, `std::getline`, allocation/deallocation operators, `__cxa_*` exception and RTTI runtime functions, and `__gxx_personality_v0`.
- Object rows include version-node markers, typeinfo names (`_ZTS*`), typeinfo objects (`_ZTI*`), vtables (`_ZTV*`), VTTs (`_ZTT*`), guard variables (`_ZGV*`), standard stream objects, locale/facet IDs, `numeric_limits` static constants, placeholders, lock tag objects, ctype masks, and old/new string ABI static members.

## Control Flow

There is no runtime control flow in this chunk. Its operational role is declarative:

- ABI generation or update tooling emits one sorted row per exported symbol.
- libstdc++ ABI checking tools compare the built shared library's exported symbol set against this baseline.
- A missing row, added row, changed version tag, or changed object size is interpreted as an ABI difference for this target/multilib.

Within the text itself, the only "flow" is the sorted progression through mangled symbol names. The chunk transitions from `std::__cxx11` function exports, to `std::` function exports, to global/operator/CXXABI functions, then to `OBJECT` rows. The final visible line is still inside the object-symbol region, so later chunks continue the baseline.

## State And Data Effects

- The file does not mutate program state. It encodes expected ABI state for this target.
- `OBJECT` rows represent externally visible data state that clients may link against, including standard streams (`cin`, `cout`, `cerr`, wide stream variants), locale category constants, facet IDs, typeinfo/vtables, guard variables for facet IDs, and static numeric limit constants.
- `FUNC` rows represent callable ABI entry points. Many are inline-adjacent or implementation-detail functions, but once exported and versioned they become part of the compatibility surface.
- The C++11 dual ABI is visible: `std::__cxx11::basic_string` and related locale/stream symbols coexist with classic `std::basic_string`/`std::string` symbols at older `GLIBCXX_3.4` versions.
- Long-double ABI state is visible through `GLIBCXX_LDBL_*` and `CXXABI_LDBL_1.3` rows for `long double`/IBM or target-specific extended precision paths.

## Dependencies

- The baseline depends on the powerpc64-linux-gnu 32-bit ABI: manglings, object sizes, vtable sizes, thunk names, and long-double symbol versions are target- and multilib-sensitive.
- The symbol names depend on libstdc++ implementation namespaces and dual ABI policy, especially `std::__cxx11`, `std::__detail`, `std::__format`, `std::__atomic0`, `std::__cxx1998`, and `std::__gnu_cxx_ldbl128`.
- The `CXXABI_*` rows depend on libsupc++/Itanium C++ ABI runtime conventions: exception allocation/throw/catch helpers, RTTI layout, guard variables, array construction helpers, dynamic cast, and personality routines.
- ABI checker consumers depend on this exact text format: `FUNC` or `OBJECT`, colon-separated fields, mangled symbol spelling, object size, and symbol version suffix.
- Demangling is not part of the file, but understanding the surface requires Itanium C++ ABI demangling for names such as `_ZTI*`, `_ZTV*`, `_ZTS*`, `_ZTT*`, and virtual thunk symbols.

## Risks And Invariants

- Any removal, spelling change, version-node change, or object-size change in this baseline can mask or introduce ABI checker failures for the 32-bit PowerPC64 libstdc++ build.
- Object sizes are high-risk on this multilib. Rows such as typeinfo, vtables, VTTs, standard streams, and static data have sizes tuned to the 32-bit ABI; copying values from a 64-bit baseline would be wrong.
- C++11 dual ABI symbols must remain separated from classic ABI symbols. Moving `std::__cxx11` symbols to old version nodes, or vice versa, would misrepresent binary compatibility.
- Newer version tags such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35` coexist with old `GLIBCXX_3.4` exports. Sorting or regeneration tools must preserve the versioned symbol identity rather than collapsing overloads by demangled name.
- Thunk symbols and vtables are compiler-layout artifacts. They are easy to misread as duplicates, but many represent distinct entry points required by multiple inheritance, virtual bases, or ABI vtable layout.
- The `OBJECT:0:<version>` rows are version-node markers, not ordinary C++ objects. Treating them like zero-sized data symbols in analysis or validation could produce false findings.

## Unresolved Cross-Chunk References

- The previous chunk contains earlier baseline rows and the start of the `std::__cxx11::moneypunct` family that this chunk continues.
- Later chunks continue the object-symbol section after the final visible fundamental typeinfo row.
- The file header, generation command, and any target-specific comments are outside this range.
- The ABI checker scripts and symbol extraction rules that consume this baseline are elsewhere under libstdc++'s ABI test/config infrastructure.
- Source definitions for the exported functions and data are spread across libstdc++ and libsupc++ implementation files, not present in this baseline chunk.
