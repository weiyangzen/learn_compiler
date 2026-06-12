# Chunk Research: chunk_b452ef0861c5_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/hppa-linux-gnu/baseline_symbols.txt`
Line range: 3504-6041

## Scope

This chunk is the second and final slice of the HPPA Linux libstdc++ ABI baseline. It contains exported dynamic-symbol expectations for `libstdc++.so` and the C++ ABI runtime on this target. The file is declarative test data, not executable source: each line names an expected exported symbol, its coarse kind, an optional object size, and the symbol-version node.

The range has two visible sections:

- Lines 3504-4605 are `FUNC:` entries.
- Lines 4606-6041 are `OBJECT:<size>:` entries.

Within this chunk there are 1102 function entries and 1436 object entries. The most common symbol versions visible here are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `CXXABI_1.3`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.11`, `GLIBCXX_3.4.26`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.15`, and `GLIBCXX_3.4.14`, with smaller groups up through `GLIBCXX_3.4.35` and `CXXABI_1.3.15`.

## APIs And ABI Surface

The first function entries continue the `std::__cxx11::basic_string<wchar_t>` export group from the previous chunk. They cover copy, allocator-aware, substring, initializer-list, fill, iterator, and pointer-range constructors; destructors; assignment operators; indexing; and append operators, mostly at `GLIBCXX_3.4.21`, plus a later substring constructor at `GLIBCXX_3.4.23`.

The next major API family is the C++11 string-based locale and stream surface:

- `std::__cxx11::collate_byname<char/wchar_t>` constructors and destructors.
- `std::__cxx11::basic_stringbuf<char/wchar_t>` buffer transfer helpers, pointer synchronization helpers, `str`, `swap`, `setbuf`, seek, overflow, pback, showmany, underflow, constructors, destructors, and move assignment.
- `std::__cxx11::messages_byname`, `numpunct_byname`, `time_get_byname`, and `moneypunct_byname` constructor and destructor exports for `char` and `wchar_t` variants.
- `std::__cxx11::basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` `str`, `swap`, constructor, destructor, and move-assignment exports for narrow and wide character streams.

Several later entries expose template instantiations and ordinary library helper APIs:

- `std::has_facet`, `std::use_facet`, and `std::__try_use_facet` instantiations for both old ABI and `std::__cxx11` locale facets.
- Stream insertion and extraction operators for character pointers, characters, iomanip helper types, strings, and `std::complex` over narrow and wide streams.
- String concatenation operators for old-ABI and `std::__cxx11` `basic_string`.
- `std::terminate`, `std::uncaught_exception`, and `std::uncaught_exceptions`.
- Floating conversion helpers such as `__to_chars_float16_t`, `__from_chars_float16_t`, `__to_chars_bfloat16_t`, and `__from_chars_bfloat16_t` at newer `GLIBCXX_3.4.31` versions.
- Assertion and one-time library initialization helpers such as `std::__glibcxx_assert_fail` and `std::ios_base_library_init`.

The chunk also records C++ ABI runtime function exports, including allocation/deallocation helpers, array cookie helpers, guard variable operations, exception allocation and throw/catch machinery, forced-unwind and foreign-exception support, demangling, RTTI comparison helpers, nested exception helpers, `__dynamic_cast`, `__gxx_personality_v0`, and the newer `__cxa_call_terminate` at `CXXABI_1.3.15`.

The object section includes:

- Version-node marker objects for `CXXABI_*`, `CXXABI_TM_1`, and `GLIBCXX_*`.
- RTTI `typeinfo`, typeinfo-name, vtable, and VTT objects for libsupc++, standard exceptions, iostreams, locale facets, filesystem errors, futures, threads, codecvt specializations, `std::pmr` resources, and C++ fundamental types.
- Static data members and constants for `std::numeric_limits`, `std::chrono` clocks, `std::moneypunct` `intl`, lock tag objects, `std::nothrow`, `std::__detail::__prime_list`, `std::ctype_base` masks, and `std::locale::id` objects.
- Guard variables for locale facet IDs, especially both old-ABI and `std::__cxx11` variants.
- Decimal and extended floating type RTTI objects such as `DF32`, `DF32x`, `DF64`, `Dd`, `De`, `Df`, `Di`, `Dn`, `Ds`, and `Du` under `CXXABI_*`.

## Control Flow

There is no runtime control flow in this chunk. Its effective control flow is driven by consumers of the baseline file:

1. A libstdc++ ABI-checking tool reads each line.
2. It compares the recorded symbol kind, optional object size, mangled symbol name, and version suffix against symbols exported by a built `libstdc++.so` for `hppa-linux-gnu`.
3. Additions, removals, size changes, or symbol-version changes become ABI compatibility diagnostics.

Ordering is meaningful for human review and diff stability but the semantic contract is per symbol. The transition at line 4606 from `FUNC` to `OBJECT` is structural; tools must parse both formats correctly.

## State And Data Effects

The baseline itself has no mutable state. The state it records is ABI state:

- Exported function identity is encoded by mangled names plus `@@` version nodes.
- Exported object identity is encoded by type, byte size, mangled name, and version node.
- Object sizes capture target-specific ABI facts for HPPA Linux. Many common sizes are small scalar constants or pointer-sized RTTI/vtable-related objects; some larger vtables or tables have sizes such as 140, 144, 148, and 1028 bytes.
- The presence of both old-ABI `std::basic_string`/locale symbols and `std::__cxx11` symbols records dual ABI compatibility.
- Newer symbol nodes in this chunk (`GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, `CXXABI_1.3.14`, `CXXABI_1.3.15`) pin the historical release version at which particular exports became part of the ABI.

## Dependencies

This data depends on the HPPA Linux libstdc++ build configuration and on the project machinery that generates and verifies baseline symbol files under `libstdc++-v3/config/abi/post`. It also depends on the exact C++ ABI implementation used by libsupc++ and the linker version-script names for `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_TM_1`.

The symbol names point back to many implementation areas outside this chunk:

- `std::__cxx11::basic_string`, string stream, and locale-facet implementation files.
- Iostream, string, complex, chrono, charconv, assertion, and initialization helpers.
- C++ exception handling, RTTI, dynamic cast, guard variables, demangling, and allocation helpers in libsupc++.
- Filesystem, future/thread, codecvt, and polymorphic memory-resource classes whose RTTI or vtables are exported here.
- Target ABI properties for HPPA, including pointer width, object layout, vtable layout, and typeinfo object sizes.

## Risks And Invariants

- This file is an ABI contract. Seemingly small edits to a mangled name, object size, or version node can mask a real ABI regression or create false ABI failures.
- The split across chunks matters. Line 3504 starts in the middle of the broader symbol table, continuing the wide `std::__cxx11::basic_string` family from the previous chunk. A merged per-file analysis must reconnect that family with lines 1-3503.
- Object-size values are target-specific. Copying sizes from another architecture would be unsafe, especially for RTTI, vtables, VTTs, locale IDs, and large tables.
- Dual ABI symbols are intentionally present. Removing either old-ABI `std::basic_string`/facet exports or `std::__cxx11` exports would break consumers built with different libstdc++ ABI settings.
- Symbol versions are compatibility boundaries. Moving an export to a newer or older `GLIBCXX_*` or `CXXABI_*` node changes the loader contract for existing binaries.
- Constructor/destructor variants (`C1`, `C2`, `D0`, `D1`, `D2`) and thunk entries are distinct ABI entries, not duplicates to collapse.
- Version-node object entries such as `OBJECT:0:GLIBCXX_3.4.35` and `OBJECT:0:CXXABI_1.3.15` are not ordinary data objects but must remain present for version-script validation.

## Unresolved Cross-Chunk References

- The previous chunk (`chunk_a97db6664af1_0001`, lines 1-3503) contains the beginning of this file, including the earlier narrow and wide string entries, many newer library APIs, and the start of the `std::__cxx11::basic_string<wchar_t>` group continued here.
- The generator and checker scripts for this baseline are outside the requested range, so this chunk does not identify the exact parser behavior beyond the visible line formats.
- Implementations for every exported function and object are outside this data file; this report only infers API families from mangled names and symbol versions.
- Cross-architecture comparison requires sibling baseline files, especially adjacent `post/*/baseline_symbols.txt` files. This chunk alone cannot determine whether a difference is HPPA-specific or common across libstdc++ targets.
