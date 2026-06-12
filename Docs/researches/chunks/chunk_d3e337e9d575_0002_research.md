# Chunk Research: chunk_d3e337e9d575_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/baseline_symbols.txt`  
Line range: 3508-6054

## Scope

This chunk is the final 2,547 lines of the i386 Solaris libstdc++ ABI baseline. It is not executable C++ source; it is a line-oriented symbol manifest used by the libstdc++ ABI checker to validate the exported dynamic-symbol set for this target.

The range starts immediately after the previous chunk, in the middle of the `std::__cxx11::basic_string<wchar_t>` exported-function family, and reaches end of file at line 6054. It contains three record kinds:

- `FUNC:<mangled-symbol>@@<version>` from lines 3508-4600: 1,093 exported function records.
- `OBJECT:<size>:<mangled-symbol-or-version-node>@@<version>` from lines 4601-6052: 1,452 exported object/data/metadata records.
- `TLS:<size>:<mangled-symbol>@@<version>` at lines 6053-6054: 2 exported thread-local records.

The chunk therefore completes the ABI surface that the first chunk began. It adds the remaining function exports plus all object, RTTI, vtable, VTT, facet ID, guard-variable, numeric-limits, version-node, and TLS entries visible in this file.

## APIs And ABI Surface

The visible `FUNC` records cover several high-level API and implementation families:

- The tail of `std::__cxx11::basic_string<wchar_t>`, including constructors, destructor variants, assignment, indexing, append/plus-equals, and internal mutation/allocation helpers continued from earlier lines.
- New-ABI C++11 string stream types under `std::__cxx11`: `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for both `char` and `wchar_t`. These include constructors, move assignment, `str()` overloads, `swap`, buffer pointer-transfer helpers, `seekoff`, `seekpos`, `overflow`, `underflow`, `pbackfail`, `showmanyc`, and synchronization helpers.
- Locale and facet APIs in `std::__cxx11`, including `collate`, `collate_byname`, `messages`, `messages_byname`, `numpunct`, `numpunct_byname`, `moneypunct`, `moneypunct_byname`, `money_get`, `money_put`, `time_get`, and `time_get_byname`.
- Older-ABI and common `std` locale/stream facets that remain ABI-visible, including `num_get`, `num_put`, `codecvt`, `ios_base::failure`, stream extraction/insertion overloads, complex stream operators, and stream buffer copy helpers.
- General libstdc++ support exports such as list-node and red-black-tree primitives, atomic flag helpers, hashing helpers, `from_chars`/`to_chars` floating-point exports, assertion and throw helpers, category singletons, exception rethrow/current-exception helpers, terminate/unexpected/new-handler APIs, and allocation/deallocation operators.
- C++ ABI runtime exports including `__cxa_*` exception, guard, vector, demangling, pure/deleted virtual, and personality-related symbols.

The `OBJECT` records represent ABI-visible data and metadata rather than callable APIs. Major object families include:

- Zero-sized version-node markers for `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` version namespaces.
- `std::numeric_limits<T>` static members for fundamental, character, integer, floating, decimal, `char8_t`, and internal base limit types. These include one-byte boolean properties and four-byte integer-valued constants such as radix, digits, exponent ranges, denorm mode, and rounding style.
- Locale category masks, `ios_base` openmode/seekdir/fmtflag/iostate constants, facet IDs, and guard variables for lazy facet-ID initialization.
- `std::__cxx11::basic_string<char>::npos` and `std::__cxx11::basic_string<wchar_t>::npos`.
- RTTI artifacts: typeinfo objects (`_ZTI...`), typeinfo names (`_ZTS...`), vtables (`_ZTV...`), and construction vtables/VTTs (`_ZTT...`) for C++ ABI classes, libstdc++ exception/error classes, stream classes, string stream classes, locale facets, codecvt bases, PMR memory resources, thread/future state, and fundamental types.
- Typeinfo and typeinfo names for newer scalar types such as `_Float16`, `_Float32`, `_Float64`, `_Float128`, `std::bfloat16_t`, `char8_t`, `char16_t`, and `char32_t`, with relevant `CXXABI_1.3.*` or `CXXABI_FLOAT128` versioning.

The `TLS` records at the end expose `std::__once_call` and `std::__once_callable`, both four-byte thread-local objects versioned `GLIBCXX_3.4.11`.

Symbol versions in this chunk span old and new ABI epochs. The largest groups are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with additional records through `GLIBCXX_3.4.35`. C++ ABI records use `CXXABI_1.3` and later `CXXABI_1.3.*` nodes, plus `CXXABI_FLOAT128` and `CXXABI_TM_1`.

## Control Flow

There is no in-file runtime control flow. Names such as constructors, destructors, `overflow`, `underflow`, `_M_*`, `__throw_*`, and `__cxa_*` refer to implementation functions elsewhere in libstdc++ or libsupc++; this baseline only records that those link-visible symbols are expected to exist with exact names, kinds, sizes where applicable, and version tags.

The implied processing flow is external:

1. Build or inspect the i386 Solaris `libstdc++.so` and related C++ ABI exports.
2. Extract current dynamic symbols in the same `FUNC`, `OBJECT`, and `TLS` textual format.
3. Compare the generated current symbol set against this baseline.
4. Report missing, additional, resized, retyped, renamed, or re-versioned symbols as ABI differences unless a deliberate baseline update accompanies an intentional ABI change.

Within this chunk, record order is part of the generated baseline convention. Functions precede objects, objects are grouped with size fields, and the last records are TLS entries. Consumers should treat mangled text plus symbol version as the authoritative key; demangled names are only a research aid.

## State And Invariants

This file stores ABI state for the `i386-solaris` target:

- Export presence: every line asserts that a symbol is expected in the target library export set.
- Symbol kind: function, object, or TLS kind is part of the ABI contract.
- Object size: for `OBJECT` and `TLS` records, the byte size is ABI-significant and target-sensitive.
- Default version binding: all visible records use default-version `@@` suffixes, binding each exported symbol to a `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, or `CXXABI_TM_1` version node.
- Dual ABI coexistence: old `std::*` stream/facet/string metadata and new `std::__cxx11::*` symbols coexist. They are not interchangeable duplicates.
- Constructor/destructor multiplicity: `C1`, `C2`, `D0`, `D1`, and `D2` symbols can demangle similarly but are distinct ABI entries.
- Metadata visibility: RTTI, vtables, VTTs, facet IDs, guard variables, numeric-limits static data, and `ios_base` constants are all part of the exported ABI surface.

The chunk also shows architecture-specific state. Many object sizes are four or eight bytes on this 32-bit Solaris target; copying these records from another architecture would risk size mismatches even where mangled names overlap.

## Dependencies

This baseline depends on libstdc++'s ABI-check infrastructure and symbol-version configuration rather than on local code in this text file. Relevant external dependencies include:

- The libstdc++ symbol extraction scripts that generate comparable current-symbol files from a built shared library.
- The testsuite ABI checker that parses baseline symbol manifests and reports compatibility differences.
- Version scripts and configure-time symbol-versioning support that assign `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` tags.
- libstdc++ and libsupc++ implementation sources for strings, string streams, stream buffers, locale facets, numeric conversion, containers, exceptions, allocation, RTTI, PMR, futures, threads, and C++ ABI runtime support.
- Target ABI details for i386 Solaris: pointer size, object layout, vtable layout, RTTI layout, TLS model, available scalar types, Solaris C runtime integration, and exported symbol policy.

The represented APIs also depend semantically on standard-library contracts for iostreams, locales, strings, memory allocation, exceptions, RTTI, `call_once`, numeric limits, and floating-point character conversion, but those contracts are implemented outside this manifest.

## Risks

- Manual editing is high risk. A one-character mangling typo, wrong size field, wrong record kind, or wrong version suffix can either fail ABI checks or hide a true ABI regression.
- The chunk starts mid-family. Full completeness for `std::__cxx11::basic_string<wchar_t>` requires reading the preceding chunk, because this range begins at constructor entries after earlier wide-string methods.
- Object records are as important as function records. Dropping RTTI, vtables, VTTs, facet IDs, guard variables, `numeric_limits` members, or `ios_base` constants can break ABI even though those entries are not ordinary functions.
- Demangled duplicate-looking entries are frequently distinct ABI symbols. Constructors, destructors, thunks, old/new ABI namespace variants, overloads, and versioned aliases must not be collapsed.
- Object-size fields are target-specific. The same source-level object may have different sizes on non-i386 or non-Solaris baselines.
- Version placement is semantic. Re-versioning a symbol from `GLIBCXX_3.4.21` to a later node, or from a `CXXABI_*` node to another, changes what existing binaries can bind to.
- Newer entries such as `GLIBCXX_3.4.35` default-constructor constraint symbols, floating `to_chars`/`from_chars` helpers, module-related ABI records from the previous chunk, and newer float typeinfo indicate recent ABI additions that need version-script coordination.
- `TLS` entries for once-call support are easy to overlook at end of file. Their kind and thread-local storage semantics are part of the ABI, not ordinary global object state.

## Unresolved Cross-Chunk References

- Lines 1-3507 contain the first half of this same i386 Solaris baseline and are required for a complete per-file report. They include all earlier `FUNC` records, especially the beginning of the `std::__cxx11::basic_string<wchar_t>` family continued here.
- Source implementations for every listed symbol live elsewhere in libstdc++ and libsupc++; this chunk only identifies expected exported ABI surface.
- Version-script definitions and symbol-selection rules are not visible in this file. Confirming why a symbol is assigned a particular `GLIBCXX_*` or `CXXABI_*` version requires reading the relevant version maps and build configuration.
- ABI-check command flow, current-symbol extraction, and comparison diagnostics are outside this line range.
- Because line 6054 is end of file, there is no following chunk needed for trailing records; unresolved context is only backward to the previous chunk and outward to implementation/tooling files.
