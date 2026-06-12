# Chunk Research: chunk_6f3c3aa253bc_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i486-linux-gnu/baseline_symbols.txt`
Line range: 3514-6102

## Scope and Role

This chunk is part of the i486 GNU/Linux libstdc++ ABI baseline, not executable C++ source. It records exported dynamic symbols and their ABI version nodes for `libstdc++`/`libsupc++` compatibility checking. The visible range contains 2,589 entries: 1,133 `FUNC` exports and 1,456 `OBJECT` exports.

The range starts in the middle of the C++11 wide-string ABI surface and then covers a broad cross-section of locale facets, string streams, iostreams, exceptions, error/future/thread support, explicit template instantiations, RTTI, vtables, VTTs, static facet identifiers, guard variables, `numeric_limits` constants, CXXABI fundamental type metadata, and newer ABI additions up through `GLIBCXX_3.4.35` and `CXXABI_1.3.15`.

## Visible APIs and ABI Surface

- C++11 wide-string symbols at the beginning include `std::__cxx11::basic_string<wchar_t>` mutators, constructors, assignment, `reserve`, `replace`, `push_back`, `pop_back`, `_M_*` implementation helpers, and `npos` object exports.
- C++11 locale and stream-buffer exports include `std::__cxx11::collate_byname`, `messages_byname`, `numpunct_byname`, `time_get_byname`, `moneypunct_byname`, `money_get`, `money_put`, `time_get`, `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`.
- Legacy/non-`__cxx11` locale and iostream exports remain present for ABI continuity: `std::messages`, `std::numpunct`, `std::time_get`, `std::time_put`, `std::money_get`, `std::money_put`, `std::basic_streambuf`, `std::basic_filebuf`, `std::basic_fstream`, `std::basic_ifstream`, `std::basic_ofstream`, `std::basic_iostream`, old `std::basic_stringbuf`/string streams, and `strstream` types.
- Global function exports include locale helpers such as `std::has_facet` and `std::use_facet`, stream insertion overloads for character/string/complex/manipulator forms, error/future category functions, exception constructors/destructors, filesystem/error internals, and several CXXABI/runtime helpers.
- Object exports include RTTI objects (`_ZTI*`), typeinfo names (`_ZTS*`), vtables (`_ZTV*`), construction vtables/VTTs (`_ZTT*`), facet `id` objects, guard variables (`_ZGV*`), `ios_base` openmode/fmtflag/iostate constants, locale category constants, `numeric_limits<T>` static constants, `std::future_category`, and CXXABI typeinfo for fundamental, decimal, and extended floating types.
- The dominant symbol versions are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `CXXABI_1.3`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.11`, `GLIBCXX_3.4.26`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.15`, and `GLIBCXX_3.4.14`, with smaller sets for later or specialized nodes such as `GLIBCXX_3.4.35`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.32`, `CXXABI_1.3.14`, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.

## Control Flow

There is no runtime control flow in this chunk. Each line is a declarative ABI expectation with the form `FUNC:<mangled-name>@@<version>` or `OBJECT:<size>:<mangled-name>@@<version>`.

The effective control flow is in the ABI validation pipeline that consumes this file: a built libstdc++ shared object is enumerated, normalized into the same symbol format, and compared against this baseline for the i486-linux-gnu target. Missing entries, changed object sizes, changed symbol versions, or unexpected additions/removals indicate an ABI change that must either be intentional and versioned or fixed before release.

## State and Data

- Function state is represented only by mangled symbol names and version nodes. The baseline does not encode implementations, inline bodies, visibility attributes beyond export presence, or calling semantics beyond what is implied by the mangled signature and version.
- Object state includes explicit byte sizes in the second field. In this chunk object sizes range across one-byte boolean-like `numeric_limits` constants, four-byte enum/integer constants and facet identifiers, eight-byte RTTI/VTT/guard/typeinfo-related objects, and larger vtables/typeinfo-name objects.
- The file preserves dual ABI state: old `std::basic_string`/locale/stream symbols under earlier `GLIBCXX_3.4` nodes coexist with `std::__cxx11` symbols under `GLIBCXX_3.4.21` and later nodes.
- Static locale state is visible through `std::locale` category objects, facet `id` objects, and their guard variables. These object entries anchor runtime locale facet registration and lazy initialization ABI.
- RTTI state is visible through typeinfo objects and typeinfo-name strings for standard exceptions, facets, streams, CXXABI implementation classes, fundamental types, decimal types, Unicode character types, `std::thread::_State`, future shared-state classes, `std::pmr::memory_resource`, and `_Float*`/`__float128` extensions.

## Dependencies

- This baseline depends on libstdc++'s symbol-version scripts and export lists matching the `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` nodes recorded here.
- The mangled signatures depend on the Itanium C++ ABI, GCC's i486 data model, and target-specific object sizes. The same C++ entity can have different object sizes or symbol availability on other architectures.
- Locale and stream entries depend on libstdc++ implementation files for facets, stream buffers, file buffers, string streams, old strstreams, `ios_base`, and the dual ABI namespace machinery.
- CXXABI and RTTI entries depend on libsupc++ runtime support, including exception typeinfo, class typeinfo vtables, fundamental typeinfo, pointer typeinfo names, array-new exception types, forced unwind, foreign exception, and extended scalar type support.
- Newer groups depend on library features introduced after the original `GLIBCXX_3.4` baseline, including C++11 dual ABI strings/locales (`GLIBCXX_3.4.21`), stringbuf allocator/move overloads (`GLIBCXX_3.4.29`), PMR (`GLIBCXX_3.4.28`), and later default-construction/string additions (`GLIBCXX_3.4.35`).

## Risks and Invariants

- The baseline is an ABI contract. Removing or renaming any symbol in this range breaks existing binaries that were linked against the recorded version node.
- Object sizes are part of the check for `OBJECT` entries. A C++ source-level change that alters vtable layout, RTTI object layout, facet `id` storage, guard variables, or static constants can create ABI drift even if the mangled name is unchanged.
- Symbol version nodes are significant. Moving a symbol from `GLIBCXX_3.4.21` to a later node, or from a `CXXABI_*` node to a `GLIBCXX_*` node, changes loader compatibility for old binaries.
- The dual ABI entries are easy to mis-handle. `std::__cxx11::*` symbols must coexist with old `std::*` symbols where both are listed; collapsing or de-duplicating them would be an ABI regression.
- Locale facet and iostream exports are tightly coupled to RTTI/vtable entries. Adding or removing virtual functions, changing key-function emission, or changing template instantiation policy can affect multiple `FUNC` and `OBJECT` entries together.
- The i486 target uses 32-bit sizes and names such as unsigned `int` length parameters in demangled signatures. Reusing this baseline for a non-i486 target would create false ABI failures.
- Some entries expose implementation-detail names such as `_M_*` helpers, `__xfer_bufptrs`, facet cache objects, and CXXABI internals. They are still exported ABI once present here, so implementation refactors must preserve them or provide compatible versioned replacements.

## Unresolved Cross-Chunk References

- The range begins mid-family at `std::__cxx11::basic_string<wchar_t>` `replace` exports. Earlier constructors, accessors, search/comparison operations, and narrow-string counterparts are likely in the previous chunk.
- The range ends at VTT exports for wide `std::basic_istream` and `std::basic_ostream`. Additional vtables, typeinfo names, CXXABI objects, or later ABI symbols may continue in the next chunk.
- This chunk cannot explain where symbols are generated in source. Mapping individual entries back to libstdc++ implementation files requires other chunks covering headers, explicit instantiation units, locale sources, stream sources, symbol version scripts, and ABI-check tooling.
- The baseline does not show the comparison driver, normalization rules, or update workflow. Those are external to this slice and are needed to understand how expected additions are approved.
- Several families appear only as object metadata here, such as vtables/typeinfo for streams, facets, exceptions, and CXXABI classes. Their function bodies and class definitions are outside this file.
