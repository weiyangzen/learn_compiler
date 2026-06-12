# Chunk Research: chunk_5872642dc4a7_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/32/baseline_symbols.txt`
Line range: 3514-6102

## Scope

This chunk is a slice of the 32-bit x86_64-linux-gnu libstdc++ ABI baseline symbol list. It is declarative ABI data, not executable source code. Each record describes an exported ABI symbol by kind (`FUNC` or `OBJECT`), optional object size, mangled name, and symbol-version node such as `GLIBCXX_3.4.21` or `CXXABI_1.3`.

The chunk contains 2,589 records:

- 1,133 `FUNC` records, from lines 3514-4646.
- 1,456 `OBJECT` records, from lines 4647-6102.
- No TLS records in this line range.

## APIs And ABI Surface

The function section begins in the middle of the `std::__cxx11::basic_string<wchar_t>` family. Lines 3514-3534 continue wide-string replacement, reserve, erase, append, assignment, creation, mutation, and push-back exports. Constructors, destructors, assignment operators, indexing, and concatenation-style operators follow. Most of these are versioned at `GLIBCXX_3.4.21`, marking the C++11 string ABI, with newer overloads at `GLIBCXX_3.4.26`, `GLIBCXX_3.4.29`, and `GLIBCXX_3.4.35`.

The dominant exported APIs visible in this chunk are:

- C++11 ABI string and string-stream APIs under `std::__cxx11`, including `basic_string`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for `char` and `wchar_t`.
- Locale and facet APIs, including `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `time_get`, `time_put`, `codecvt`, `ctype`, `num_get`, and `num_put`, in both legacy `std::` and C++11 `std::__cxx11` forms.
- Stream extraction and insertion overloads for strings, character pointers, characters, manipulators, and `std::complex`.
- Runtime support exports such as virtual/non-virtual thunks for stream destructors, global `operator new`/`operator delete` overloads, aligned/sized delete overloads under CXXABI versions, atomic flag helper functions, `from_chars`/`to_chars` floating-point helpers, wait/notify internals, and formatting internals.
- ABI objects for version nodes, placeholders, `numeric_limits` constants, locale category constants, facet IDs, guard variables, vtables, VTTs, RTTI objects, and RTTI names.

The object section includes 55 zero-sized version-node marker objects such as `OBJECT:0:GLIBCXX_3.4.*`, `OBJECT:0:CXXABI_1.3.*`, `OBJECT:0:CXXABI_FLOAT128`, and `OBJECT:0:CXXABI_TM_1`. These encode available version namespaces in the baseline and are part of ABI validation even though they are not ordinary data objects.

## Control Flow

There is no control flow in this file chunk. The apparent ordering is a sorted or generated ABI-symbol ordering. Semantic flow should be inferred as export grouping only:

1. Continued `std::__cxx11::basic_string<wchar_t>` member exports at the chunk start.
2. C++11 locale/string-buffer/string-stream class member exports.
3. Locale facet `use_facet` and `__try_use_facet` template instantiations.
4. Stream operators, destructor thunks, allocation/deallocation operators, atomics, formatting, wait/notify, and char-conversion helpers.
5. Object exports for ABI version nodes and static data/metadata.
6. RTTI, vtable, VTT, and typeinfo-name exports at the chunk end.

## State And Data

The `OBJECT` records are the state-bearing ABI commitments in this chunk. They include object sizes, which are architecture- and ABI-sensitive on this 32-bit baseline. Important groups include:

- `std::numeric_limits<T>` static constants for fundamental, Unicode, floating, and extended floating types. Sizes include many 1-byte boolean traits and 4-byte integer-like constants.
- `std::placeholders::_1` through at least `_29` entries in this chunk, represented as 1-byte objects.
- Locale/facet identity objects such as `std::*::id`, `std::__cxx11::*::id`, and their 8-byte guard variables.
- Public constants from `std::locale` and `std::ios_base`, including open modes, seek dirs, format flags, state bits, and locale category masks.
- Vtables and typeinfo for iostream, streambuf, locale facet, codecvt, exception, future, thread, pmr, and C++ ABI runtime types.
- Typeinfo and typeinfo-name records for fundamental, pointer, decimal, fixed-width character, `_Float*`, `__float128`, and `std::bfloat16_t` types.

The largest object sizes visible are 1028-byte objects, likely large exported locale/cache tables. Any change to these object names, sizes, or version tags would be ABI-significant.

## Dependencies

This baseline slice depends on several ABI and library contracts:

- GNU symbol versioning: records are versioned against `GLIBCXX_3.4` through `GLIBCXX_3.4.35`, plus `CXXABI_1.3` through newer CXXABI nodes, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.
- Itanium C++ ABI naming and runtime metadata: constructors/destructors, thunks, vtables, VTTs, RTTI objects, and typeinfo-name symbols use Itanium ABI mangling and layout expectations.
- libstdc++ dual ABI: both legacy `std::basic_string`/streams and C++11 `std::__cxx11` string/locale/stream exports appear, so consumers may link against either ABI family.
- 32-bit target layout: object sizes such as 4-byte `npos`, 8-byte typeinfo pointers/guard variables, and vtable sizes are specific to this baseline target.
- C library and platform interfaces are indirectly visible through `__mbstate_t`, stdio filebufs, atomics, allocation functions, and floating conversion helpers.

## Risks

The primary risk in this chunk is accidental ABI drift. Because this is a baseline file, changes are usually expected only when intentionally updating the libstdc++ ABI baseline for the target. Risk areas include:

- Dropping or renaming any `std::__cxx11` string/stream/facet symbol can break binaries built against the C++11 libstdc++ ABI.
- Changing symbol-version assignments is high risk. For example, moving a `GLIBCXX_3.4.21` export to a newer node would make old binaries fail to resolve it.
- Object-size changes in `OBJECT:<size>:` records can indicate layout or data-definition changes. This is especially sensitive for vtables, VTTs, typeinfo, guard variables, facet IDs, `numeric_limits`, and public constants.
- Constructor/destructor duplicate-looking entries are often distinct ABI forms (`C1`/`C2`, `D0`/`D1`/`D2`) after demangling. They should not be deduplicated by demangled text alone.
- The chunk includes newer C++ library surfaces such as formatting internals, wait/notify internals, `from_chars` for floating types, `char8_t` codecvt objects, `_Float*`, `__float128`, and `std::bfloat16_t` RTTI. These depend on recent GCC/libstdc++ and target feature configuration.
- The zero-sized version-node objects are easy to misclassify as irrelevant, but they are part of the ABI baseline comparison.

## Unresolved Cross-Chunk References

- The chunk starts at line 3514 inside the `std::__cxx11::basic_string<wchar_t>::replace` overload set. Lines immediately before this chunk contain earlier wide-string copy/move and replacement overloads, so full coverage of the wide-string API family requires the previous chunk.
- The chunk ends at line 6102 on VTT records for `std::basic_istream` and `std::basic_ostream`. Additional VTT, vtable, or RTTI records may continue in the following chunk.
- Many families are only partially visible here because this file is one large generated ABI listing. The merged per-file report should reconcile adjacent chunks for complete symbol families: `basic_string`, `basic_stringbuf`, locale facets, iostreams, typeinfo, vtables, and version-node objects.
- The report cannot infer the generator script, expected sort order, or whether differences are intentional without comparing this baseline to its generation inputs and adjacent architecture baselines.
