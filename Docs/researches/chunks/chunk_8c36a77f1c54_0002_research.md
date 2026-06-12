# Chunk Research: chunk_8c36a77f1c54_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/alpha-linux-gnu/baseline_symbols.txt`
Line range: 3428-6154

## Scope

This chunk is the final slice of the Alpha GNU/Linux libstdc++ ABI baseline symbol list. It starts in the middle of the `std::__cxx11::basic_string<char>` symbol family and runs through the end of the file. The content is not executable C++ source; it is a declarative ABI inventory consumed by libstdc++ ABI-checking machinery to compare the exported symbols of a built library against the expected baseline for this target.

The visible range contains 2,727 baseline records: 1,185 `FUNC` records followed by 1,542 `OBJECT` records. `FUNC` records occupy lines 3428-4612, and `OBJECT` records occupy lines 4613-6154. Records use two main shapes:

- `FUNC:<symbol>@<version>` or `FUNC:<symbol>@@<version>` for exported functions and default-versioned function symbols.
- `OBJECT:<size>:<symbol>@<version>` or `OBJECT:<size>:<version-node>` for exported data, RTTI, vtables, guard variables, static ids, and version-node records.

## APIs And ABI Surface

The chunk exposes large groups of libstdc++ ABI entries rather than source-level declarations:

- C++11 ABI string symbols under `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`, including mutation, construction, assignment, iterator, replacement, `string_view` adapter, `data`, `npos`, and internal helper symbols. Most are tagged `GLIBCXX_3.4.21`, with later additions such as `GLIBCXX_3.4.23` and `GLIBCXX_3.4.26`.
- C++11 ABI string stream symbols for `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`, for both narrow and wide character specializations.
- Locale facet symbols for `collate`, `messages`, `numpunct`, `time_get`, `money_get`, `money_put`, `moneypunct`, `ctype`, and `codecvt`, including both old ABI `std::` and new ABI `std::__cxx11` forms.
- Long-double Alpha-specific ABI variants under `std::__gnu_cxx_ldbl128`, tagged mainly with `GLIBCXX_LDBL_3.4` and `CXXABI_LDBL_1.3`.
- Runtime support symbols for exceptions, terminate/unexpected/new handlers, exception pointers, `uncaught_exception(s)`, `future_category`, system/generic/iostream categories, red-black tree helpers, stream inserters/extractors, complex I/O, atomics, and math long-double wrappers.
- C++ ABI symbols under `CXXABI_*`, including ABI version nodes, typeinfo/vtable objects for `__cxxabiv1` classes, exception machinery, guard variables, array allocation cookies, dynamic casts, demangling support, and transaction memory symbols.
- Object records for typeinfo names (`_ZTS*`), typeinfo objects (`_ZTI*`), vtables (`_ZTV*`), construction vtables (`_ZTT*`), facet ids, guard variables (`_ZGV*`), `ios_base` statics, stream globals, string statics, and category objects.

The version tags visible in this chunk span `GLIBCXX_3.4` through newer `GLIBCXX_3.4.*` releases, `GLIBCXX_LDBL_*`, `CXXABI_*`, `CXXABI_LDBL_1.3`, and `CXXABI_TM_1`. The dominant tags are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, reflecting coexistence of the original ABI and the C++11 string ABI.

## Control Flow

There is no in-file control flow. ABI validation control flow is external and likely treats this file as sorted line-oriented data:

1. Build or test tooling extracts the actual dynamic symbol table from a target libstdc++ build.
2. The extracted symbols are normalized into records compatible with this baseline format.
3. The generated record set is compared with this baseline.
4. Missing, extra, or version-shifted records are reported as ABI changes for `alpha-linux-gnu`.

Within the chunk, ordering is semantically important for deterministic diffs and tooling output. The transition from `FUNC` to `OBJECT` records at line 4613 shows the file is grouped by record kind. Object records are further ordered by encoded size and symbol name/version, including zero-sized version-node records before concrete object exports.

## State And Data Effects

This file has no runtime mutable state. Its practical state is the expected ABI contract for the target configuration:

- Each line records a required or accepted exported symbol, optional/default version marker, and for objects a recorded size.
- `@@` marks the default version of a versioned symbol, while single `@` records non-default compatibility versions.
- `OBJECT:<size>:` records bind data-symbol ABI to both symbol version and object size; changing a class layout, RTTI object, vtable, facet id, or global object can surface here.
- Version-node records such as `OBJECT:0:CXXABI_1.3` and `OBJECT:0:GLIBCXX_3.4` preserve the library's version definition surface even when no mangled symbol follows the size field.

The stateful consumers are ABI-check scripts and release processes. A change to this chunk can cause ABI test pass/fail changes even though it does not alter compiled code by itself.

## Dependencies

The chunk depends on conventions and producers outside the visible range:

- GNU symbol versioning syntax and Itanium C++ ABI mangling, including default-version `@@`, compatibility-version `@`, RTTI/typeinfo/vtable naming, thunks, constructors/destructors, and namespace encodings.
- libstdc++ ABI-check infrastructure under the broader `libstdc++-v3/config/abi` and testsuite machinery, which interprets `baseline_symbols.txt`.
- The Alpha GNU/Linux target ABI, especially long-double behavior represented by `GLIBCXX_LDBL_*`, `CXXABI_LDBL_*`, and `__gnu_cxx_ldbl128` symbols.
- The rest of the same baseline file, since earlier lines contain the beginning of this target's symbol inventory and the start of the `std::__cxx11::basic_string<char>` family.
- Source definitions across libstdc++ and libsupc++ that produce these symbols: strings, streams, locale facets, exception runtime, atomics, filesystem-era categories, codecvt implementations, and C++ ABI support.

## Risks And Invariants

- The requested chunk begins mid-family. Lines before 3428 contain preceding `std::__cxx11::basic_string<char>` entries, so analyzing this chunk alone cannot prove the family is complete.
- The file ends at line 6154 in this chunk. There is no later chunk for this file, so any unresolved trailing references are semantic rather than textual.
- Record syntax is compact but fragile. Misclassifying `OBJECT:0:<version>` records as ordinary symbols, or parsing versions only from `@@`, would drop version-node records and compatibility-version records.
- Object sizes are ABI-significant. A size change in vtables, RTTI, facet ids, stream globals, category objects, or static members can indicate a real ABI drift even if the mangled name is unchanged.
- Default-version markers matter. Replacing `@@` with `@`, or moving a symbol between `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.26`, `CXXABI_*`, or `GLIBCXX_LDBL_*` changes link-time behavior for users.
- The old ABI and new C++11 ABI coexist in the same range. Removing old `std::basic_string`/stream entries while keeping `std::__cxx11` entries, or the reverse, would break compatibility for different `_GLIBCXX_USE_CXX11_ABI` consumers.
- Long-double symbols are target-sensitive. Alpha-specific `ldbl128` entries should not be blindly synchronized with non-Alpha baselines.
- Many entries are generated from binary symbol extraction. Manual edits risk masking real ABI regressions or creating impossible expected symbols unless accompanied by the corresponding library implementation change and ABI review.

## Unresolved Cross-Chunk References

- The start of the `std::__cxx11::basic_string<char>` export family is in the previous chunk, including earlier member functions and constructors before line 3428.
- Earlier chunks contain all initial `FUNC` families that sort before this range; this report cannot determine whole-file ordering or complete symbol counts without them.
- The ABI-checking scripts, extraction commands, and acceptance policy that consume this baseline are outside this file.
- The implementation sources that define these symbols are distributed across libstdc++, libsupc++, locale, stream, string, atomic, exception, and target-specific long-double code outside this chunk.
- The reason for each version introduction, especially later tags such as `GLIBCXX_3.4.26`, `GLIBCXX_3.4.28`, `CXXABI_1.3.12`, and `CXXABI_TM_1`, is not encoded in the baseline and must be resolved from GCC/libstdc++ changelogs or symbol map files.
