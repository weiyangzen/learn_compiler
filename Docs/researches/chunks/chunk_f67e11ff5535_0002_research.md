# Chunk Research: chunk_f67e11ff5535_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/baseline_symbols.txt`
Line range: 3456-6466

## Scope and Format

This chunk is a flat ABI baseline segment for the s390x GNU/Linux libstdc++ target. It contains exported symbol records, not executable code. Each record has a symbol kind prefix, a mangled symbol name, and an ELF symbol version after `@@`. `FUNC:` rows describe exported callable symbols. `OBJECT:<size>:` rows describe exported data symbols, vtables, typeinfo objects, typeinfo names, guard variables, version marker nodes, and constant objects with the recorded ABI size.

The requested line range contains 3,011 records:

- 1,432 `FUNC` records from lines 3456-4887.
- 1,579 `OBJECT` records from lines 4888-6466.

Line 4888 is the only kind transition in this chunk, from functions to objects.

## API Surface

The first part of the chunk is dominated by `std::__cxx11` ABI exports introduced for the dual C++11 ABI. It begins in the middle of the locale facet area with `std::__cxx11::moneypunct<wchar_t, true>` destructors, then lists the exported members of `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`. These include internal storage helpers (`_M_destroy`, `_M_dispose`, `_M_create`, `_M_mutate`, `_M_set_length`), iterator/range construction helpers, mutating APIs (`append`, `assign`, `insert`, `replace`, `erase`, `resize`, `push_back`, `pop_back`, `reserve`), element access (`at`, `front`, `back`, `data`, `operator[]`), constructors, destructors, and assignment operators. Newer version tags appear on selected string helpers, such as `GLIBCXX_3.4.29` for no-argument `reserve`, `GLIBCXX_3.4.31` for cold replace helpers, `GLIBCXX_3.4.32` for allocation helpers, `GLIBCXX_3.4.34` for pointer construction variants, and `GLIBCXX_3.4.35` for default-construction constraint variants.

The next visible family covers `std::__cxx11` string-buffer and string-stream classes for `char` and `wchar_t`: `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`. The exported set includes `str()` accessors, move-aware `str()` overloads, constructors taking open modes, allocators, strings, moved stream buffers, destructors, and move assignment/swap operations. Many of the move and allocator-aware stream-buffer overloads are tagged `GLIBCXX_3.4.29`, showing that this baseline captures later ABI additions as separate versioned symbols.

Locale and formatting exports are also substantial. The chunk lists `std::__cxx11` locale facets and byname facets for collate, messages, numpunct, time_get, money_get, money_put, and moneypunct, plus non-`__cxx11` locale facet instantiations. It includes many explicit `has_facet`, `use_facet`, and `__try_use_facet` instantiations for both old and new locale-facet types. There are s390x long-double-specific `std::__gnu_cxx_ldbl128` facet exports under `GLIBCXX_LDBL_*`, including num_get, num_put, money_get, and money_put support.

Other functional API clusters visible in the chunk include:

- `std::__detail` waiting and notification helpers and `std::__format` helpers under newer `GLIBCXX_3.4.34` and `GLIBCXX_3.4.35` tags.
- List-node and tree-node implementation helpers such as `_List_node_base` operations.
- Iostream, streambuf, filebuf, basic_ios, istream, ostream, fstream, stringstream, and old strstream functions.
- Exception and error helpers, including `std::__throw_*`, `std::error_category` operations, exception pointer support, nested exception support, and future category exports.
- Character conversion APIs such as `std::from_chars` and `std::to_chars` for floating-point types, including long-double variants under `GLIBCXX_LDBL_3.4.29` and half/bfloat helper exports under `GLIBCXX_3.4.31`.
- C++ ABI runtime exports such as `__cxa_*` functions, RTTI support helpers, exception handling hooks, and `__cxa_tm_cleanup`.

The object section begins with zero-sized version marker nodes for `CXXABI_*`, `CXXABI_LDBL_1.3`, `CXXABI_TM_1`, `GLIBCXX_*`, and `GLIBCXX_LDBL_*`. It then lists ABI data objects including vtables (`_ZTV*`), typeinfo objects (`_ZTI*`), typeinfo names (`_ZTS*`), VTT tables (`_ZTT*`), initialization guard variables (`_ZGV*`), `std::locale::id` objects, `std::numeric_limits` constants, placeholders, iostream flags, codecvt objects, `std::pmr` RTTI/vtables, and CXXABI typeinfo objects for fundamental, array, function, enum, class, pointer, pointer-to-member, and floating extended types.

## Control Flow

There is no source-level control flow in this chunk. The practical control flow is in the downstream ABI checking pipeline:

1. Build libstdc++ for the s390x-linux-gnu target.
2. Extract exported dynamic symbols from the built library.
3. Normalize symbol records into the `FUNC:` and `OBJECT:<size>:` baseline format.
4. Compare the generated symbol list against this file.
5. Report missing symbols, unexpected new exports, symbol-version changes, or object-size changes as ABI drift.

Within this chunk the ordering is meaningful for deterministic comparison: callable exports are listed first, then object exports. The object section starts with version-node markers before concrete ABI objects, and later object rows are sorted by mangled name/size ordering conventions used by the baseline generator. Consumers should treat the file as data for exact comparison, not as a script.

## State and ABI Contracts

The persistent state represented here is the expected exported ABI for one target. Important state dimensions are:

- Symbol existence: each row records an expected externally visible symbol.
- Symbol kind: `FUNC` versus `OBJECT` is part of the ABI contract.
- Object size: the integer after `OBJECT:` is significant for vtables, typeinfo objects, constants, and locale ids.
- Symbol version: the suffix after `@@` binds each symbol to a GLIBCXX, CXXABI, GLIBCXX_LDBL, CXXABI_LDBL, or CXXABI_TM version namespace.
- Dual ABI separation: old `std::` and new `std::__cxx11` symbols coexist and must not be collapsed.
- s390x long-double ABI: `GLIBCXX_LDBL_*`, `CXXABI_LDBL_1.3`, and `__gnu_cxx_ldbl128` symbols encode target-specific long-double behavior.

Version distribution in this line range is broad. The largest groups are `GLIBCXX_3.4` with 1,275 entries, `GLIBCXX_3.4.21` with 858 entries, `CXXABI_1.3` with 161 entries, and `GLIBCXX_LDBL_3.4` with 84 entries. The chunk also records later additions up to `GLIBCXX_3.4.35` and `CXXABI_1.3.17`, plus zero-sized version marker rows for `GLIBCXX_3.4.33` even where no non-marker symbol using that version is visible in this range.

## Dependencies

This baseline depends on GCC/libstdc++ ABI generation and test machinery outside this chunk, especially tooling that extracts, demangles for diagnostics, and compares exported ELF symbols. The visible records depend conceptually on:

- libstdc++ implementation headers and sources for strings, streams, locales, futures, format, charconv, memory resources, exceptions, and system errors.
- libsupc++ and the Itanium C++ ABI runtime for `__cxa_*`, RTTI, vtables, and exception support symbols.
- GNU symbol version scripts that assign `GLIBCXX_*`, `CXXABI_*`, and long-double-specific version nodes.
- s390x target configuration, including the long-double and `__float128` ABI choices reflected by `GLIBCXX_LDBL_*`, `CXXABI_LDBL_1.3`, `_Float*`, and `__float128` typeinfo/numeric-limits symbols.
- Locale, iostream, and codecvt implementation details whose facet ids, guard variables, typeinfo, and vtables are externally visible.

## Risks

The main risk is accidental ABI drift. Removing, renaming, changing the version of, or changing the object size of any row can break binary compatibility for existing s390x libstdc++ users or cause ABI tests to fail. This chunk is especially sensitive because it includes both user-visible APIs and implementation details that are nonetheless exported ABI, such as `basic_string` internals, vtables, RTTI objects, facet ids, guard variables, and numeric-limits constants.

Dual-ABI entries are a second risk. Similar-looking old `std::basic_string`/locale symbols and new `std::__cxx11` symbols must remain distinct. A change that appears to be an implementation cleanup can accidentally remove one ABI family or bind a symbol to the wrong version node.

The s390x long-double rows carry target-specific risk. The `__gnu_cxx_ldbl128`, `GLIBCXX_LDBL_*`, and `CXXABI_LDBL_*` symbols must match the target's long-double mode and symbol-version script. Cross-target edits copied from another architecture baseline could silently encode the wrong long-double ABI.

The object rows are easy to misread because zero-sized version-node records are mixed with real exported data objects. Automated checks must preserve the difference between version marker objects, vtables, typeinfo, guard variables, and constants. Object-size changes may be intentional only when backed by an accepted ABI policy update.

## Unresolved Cross-Chunk References

This chunk starts in the middle of a symbol family. Earlier chunks are needed to see the preceding `std::__cxx11::moneypunct` and possibly other locale facet function exports before line 3456.

This chunk ends while locale facet `id` objects are still being listed. Later chunks are needed to see the remaining object exports after line 6466, including any continuation of locale ids, guard variables, vtables, typeinfo names, and versioned objects.

Whole-file context is required to confirm global sort order, total symbol counts, and whether every zero-sized version marker has matching non-marker symbols elsewhere in the file. It is also needed to determine whether apparent gaps, such as version nodes visible in this range without corresponding non-marker rows in the same range, are normal because their concrete symbols appear in other chunks.
