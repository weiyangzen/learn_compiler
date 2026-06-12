# Chunk Research: chunk_fe044c3facbd_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/riscv64-linux-gnu/baseline_symbols.txt`
Line range: 3514-6150

## Scope

This chunk is the final 2,637 lines of the RISC-V 64-bit GNU/Linux libstdc++ ABI baseline. It is declarative symbol data rather than executable source code. Each record advertises an exported ABI symbol as either `FUNC:<mangled-name>@@<version>` or `OBJECT:<size>:<mangled-name-or-version>@@<version>`.

The range contains 1,129 function records followed by 1,508 object records. Line 3514 begins in the middle of the C++11 ABI `std::__cxx11::basic_string<wchar_t>` export group, and line 6150 is the end of the file. The function/object split occurs at line 4643.

## APIs And ABI Surface

The function half, lines 3514-4642, records exported callable ABI entries. Major API families visible in this chunk include:

- `std::__cxx11::basic_string<wchar_t>` mutation, construction, assignment, indexing, append, reserve, and replacement exports, including newer ABI tags such as `GLIBCXX_3.4.29` for `reserve()` and `GLIBCXX_3.4.35` default-construction constraint variants.
- C++11 ABI locale facets under `std::__cxx11`, including `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, and `money_put`, with both `char` and `wchar_t` instantiations and by-name facet constructors/destructors.
- C++11 ABI string stream types: `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`, including move constructors, allocator-aware constructors, `str`, `swap`, seek, overflow, underflow, and internal buffer pointer transfer helpers.
- Legacy pre-C++11 ABI stream/string/facet exports, including `std::basic_string`, classic locale facets, `std::strstream`, and stream insertion/extraction helpers, alongside equivalent `std::__cxx11` overloads.
- Runtime/library support helpers: `std::ios_base`, `std::basic_ios`, exception throw helpers, `std::terminate`, `set/get_terminate`, `set/get_unexpected`, `std::current_exception`, `std::rethrow_exception`, `std::future_category`, `std::system_category`, `std::generic_category`, `std::iostream_category`, and `std::notify_all_at_thread_exit`.
- Container/algorithm support symbols such as `std::_Rb_tree_*`, `std::__detail::_List_node_base`, `std::__cxx1998::_List_node_base`, stream buffer copy helpers, grouping verification, `std::_Hash_bytes`, and `std::_Fnv_hash_bytes`.
- Numeric conversion exports: `std::from_chars`/`std::to_chars` for floating types, plus `_Float16` and `bfloat16_t` conversion helpers under `GLIBCXX_3.4.31`.
- Newer library internals under `GLIBCXX_3.4.34` and `GLIBCXX_3.4.35`, including `std::__format` locale conversion/vformat helpers, atomic wait/notify internals, and sync buffer mutex access.
- C and C++ ABI runtime symbols such as `operator new`, `operator delete`, sized and aligned allocation/deallocation overloads, `__cxa_*` exception/thread hooks, and exported atomic flag functions.

The object half, lines 4643-6150, records exported data objects and ABI metadata. Major groups include:

- Zero-sized version marker objects for every visible `CXXABI_*`, `CXXABI_TM_1`, and `GLIBCXX_*` version node through `GLIBCXX_3.4.35`.
- Vtables, typeinfo objects, typeinfo names, and VTT objects for libstdc++, CXXABI runtime classes, stream classes, locale facets, exceptions, codecvt classes, filesystem errors, futures, threads, and PMR resources.
- Standard stream objects such as `std::cin`, `std::cout`, `std::cerr`, `std::clog`, and wide-stream counterparts.
- Locale category constants, `ios_base` format/openmode/state constants, ctype masks, facet IDs, facet guard variables, and locale/facet static state.
- `std::numeric_limits` exported constants for fundamental, character, extended integer, and character-encoding types, including `char8_t`, `char16_t`, `char32_t`, `__int128`, and `unsigned __int128`.
- Fundamental and pointer RTTI for built-in types, GNU decimal types, `_Float*` types, `std::bfloat16_t`, `char8_t`, `decltype(nullptr)`, const pointer variants, and CXXABI internal type-info classes.

## Control Flow

There is no executable control flow in this file. The only ordering is the generated ABI-baseline ordering:

- Function records run from line 3514 through line 4642.
- Object records begin at line 4643 and continue through line 6150.
- Within the function section, related overload sets are grouped by mangled symbol ordering and version tag.
- Within the object section, records are grouped primarily by exported object size and then by mangled symbol ordering.

Consumers treat this as expected-output data for ABI comparison, not as code to execute. The effective control flow is in external ABI-checking scripts that parse these records and compare them with symbols produced by a target libstdc++ build.

## State

The chunk encodes expected exported ABI state for the `riscv64-linux-gnu` libstdc++ build:

- Symbol kind: `FUNC` or `OBJECT`.
- Object byte size for `OBJECT` records. These sizes are ABI-significant and reflect the RISC-V 64-bit data model and libstdc++ layout choices.
- Mangled symbol identity, including namespace, template instantiation, ABI tags such as `B5cxx11`, constructors/destructors, thunks, RTTI, VTT, and vtables.
- Symbol version node, dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with newer exported additions through `GLIBCXX_3.4.35` and CXXABI additions through `CXXABI_1.3.17`.

Observed version distribution in this chunk is concentrated in older baseline versions, especially `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, but it also includes modern additions for C++20/23 library support: `GLIBCXX_3.4.29` string stream and character conversion entries, `GLIBCXX_3.4.31` facet lookup and half/bfloat conversions, `GLIBCXX_3.4.34` format locale conversion, and `GLIBCXX_3.4.35` format/atomic wait/syncbuf/string-construction entries.

## Dependencies

The file depends on the ABI extraction and comparison machinery used by libstdc++ tests. The visible records imply dependencies on:

- The Itanium C++ ABI mangling, RTTI, vtable, VTT, constructor/destructor, and thunk naming model.
- GNU symbol versioning for `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_TM_1`.
- RISC-V 64-bit GNU/Linux ABI layout, especially exported object sizes for vtables, RTTI, standard streams, and facet/static objects.
- libstdc++ implementation headers and sources for strings, streams, locales, filesystem, futures, PMR, format, atomics, exceptions, and CXXABI runtime support.
- External tools such as `nm`, `readelf`, `objdump`, `c++filt`, or libstdc++'s own ABI scripts that generate and validate this baseline.

## Risks

- Any symbol rename, removed export, changed version node, changed object size, or changed thunk/vtable/typeinfo emission can become an ABI regression for `riscv64-linux-gnu`.
- The chunk straddles old and new libstdc++ ABIs. `std::basic_string` and `std::__cxx11::basic_string` exports coexist; accidental removal of either family can break binaries built with different `_GLIBCXX_USE_CXX11_ABI` settings.
- Object sizes are architecture-sensitive. Changes that are harmless on another target may fail this baseline on RISC-V 64-bit if vtable, RTTI, standard stream, or facet object layout changes.
- Newer entries under `GLIBCXX_3.4.34` and `GLIBCXX_3.4.35` are especially sensitive because they document recently added exports for format, atomic wait, syncbuf, and constrained string construction.
- The object section includes many one-byte and four-byte constants for `numeric_limits`, ctype masks, locale categories, and iostream flags. These are easy to overlook because they are data symbols, but changing their export status or size is still ABI-visible.
- This chunk ends at EOF, so downstream merge logic must not expect a following chunk to complete any symbol group after line 6150.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `std::__cxx11::basic_string<wchar_t>` group. Earlier overloads and related `std::__cxx11::basic_string<char>` exports are outside this range and need the previous chunk for a full string ABI inventory.
- The generated provenance of the baseline is outside this chunk. The scripts and build configuration that produce these records must be researched elsewhere in `libstdc++-v3` to explain how symbol extraction, sorting, and version filtering are performed.
- Function implementation bodies are not present here. Behavioral details for listed APIs live in libstdc++ source/header files such as string, stream, locale, format, atomic, filesystem, future/thread, and CXXABI implementation units.
- The object records include RTTI/vtable/VTT symbols whose class definitions and inheritance relationships are not visible in this file. Those require cross-reference with the corresponding libstdc++ classes.
- The chunk includes CXXABI runtime symbols and fundamental typeinfo objects, but the ABI runtime implementation and target-specific emission rules are outside this baseline file.
