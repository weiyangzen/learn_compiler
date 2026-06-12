# Chunk Research: chunk_41b6081927d4_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/aarch64-linux-gnu/baseline_symbols.txt`  
Line range: 3514-6149

## Scope

This chunk covers the final 2,636 lines of the AArch64 GNU/Linux libstdc++ ABI baseline symbol manifest. The file ends at line 6149, so this range is the tail of the baseline. It is not C++ source code; it is a generated/reference symbol list used by libstdc++ ABI checks to compare actual shared-library exports against the expected AArch64 baseline.

The chunk starts mid-symbol-family inside `std::__cxx11::basic_string<wchar_t>` overloads and then proceeds through the remaining function exports, C++ ABI runtime exports, version-node pseudo-objects, data objects, RTTI/typeinfo names, vtables, VTTs, facet IDs, and guard variables.

## APIs And ABI Surface

Each line records one expected exported dynamic symbol. Visible line formats are:

- `FUNC:<mangled-symbol>@@<version>` for exported functions.
- `OBJECT:<size>:<mangled-symbol-or-version-node>@@<version>` for exported objects, RTTI artifacts, vtables, guard variables, static data, and zero-sized version-node markers.

The chunk contains 1,129 `FUNC` entries and 1,507 `OBJECT` entries. Important exported API families visible here include:

- C++11 ABI string and stream types in namespace `std::__cxx11`, including `basic_string<wchar_t>`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` overloads for `char` and `wchar_t`.
- Locale/facet families in both the new `std::__cxx11` ABI namespace and older `std` ABI namespace: `collate`, `collate_byname`, `messages`, `messages_byname`, `numpunct`, `numpunct_byname`, `moneypunct`, `moneypunct_byname`, `money_get`, `money_put`, `time_get`, and `time_get_byname`.
- I/O and formatting APIs: stream insertion/extraction overloads, `std::ios_base` operations, manipulators such as `setbase`, `setfill`, `setiosflags`, `setprecision`, `setw`, and `resetiosflags`, string concatenation overloads, `std::complex` stream operators, and `std::__format` helpers.
- Library internals that are nevertheless ABI-visible: string buffer pointer-transfer helpers, list node operations, atomic wait/notify helpers, `std::__detail::__wait_impl`, `std::__detail::__notify_impl`, and `std::__detail::__wait_until_impl`.
- Allocation and deallocation operators, including ordinary, nothrow, sized, and aligned `operator new`/`operator delete` forms.
- Itanium C++ ABI runtime entry points: `__cxa_*` exception/guard/vector APIs, `__dynamic_cast`, `__gxx_personality_v0`, and `__cxa_demangle`.
- Data/metadata objects: typeinfo (`_ZTI...`), typeinfo names (`_ZTS...`), vtables (`_ZTV...`), VTTs (`_ZTT...`), locale category masks, `ios_base` flags, facet IDs, guard variables for facet IDs, string `npos`, legacy string `_Rep::_S_max_size`, and error/future category singletons.

Symbol versions visible in this chunk span `GLIBCXX_3.4` through `GLIBCXX_3.4.35`, plus `CXXABI_1.3` through newer `CXXABI_1.3.x` versions and `CXXABI_TM_1`. The most common versions in this range are `GLIBCXX_3.4`, representing long-standing ABI surface, and `GLIBCXX_3.4.21`, representing the C++11 ABI namespace additions.

## Control Flow

There is no executable control flow in this file. Runtime control flow belongs to the libstdc++ and libsupc++ implementations that define these symbols, not to the baseline manifest.

The operational flow implied by this chunk is the ABI-check flow:

1. Build or inspect the target libstdc++ shared library for AArch64 GNU/Linux.
2. Extract exported dynamic symbols with their symbol kind, object size where applicable, mangled name, and symbol version.
3. Compare the extracted result against `baseline_symbols.txt`.
4. Treat missing, extra, resized, renamed, or re-versioned symbols as ABI drift unless an intentional baseline update accompanies a library ABI change.

Within the chunk, entries are sorted/grouped by symbol spelling and kind rather than by source file. Functions appear first through line 4642; object entries follow from line 4643 to the end. Object entries are additionally grouped by object size because the ABI checker records object byte sizes as part of the baseline.

## State And Invariants

- The baseline is declarative state: it captures the expected exported ABI for this target triple after a known-good libstdc++ build.
- Function entries are identified by mangled name plus symbol version. A source-level overload change is visible here only if it changes the exported mangled symbol or version.
- Object entries include an expected size field. Size changes to RTTI, vtables, facet IDs, category masks, or exported static data are ABI-significant in this baseline.
- Zero-sized `OBJECT:0:<version-node>@@<same-version>` lines are version-node markers, not ordinary C++ objects. They preserve the set of exported version namespaces such as `GLIBCXX_3.4.35` and `CXXABI_1.3.17`.
- Constructor/destructor symbols appear in multiple ABI forms (`C1`, `C2`, `D0`, `D1`, `D2`) and must not be deduplicated by demangled display name.
- The file stores mangled names. Demangling is useful for research, but any automated comparison must use the exact mangled text and version tags.
- This final chunk includes the end of file, so there is no following chunk needed to resolve trailing entries.

## Dependencies

- The manifest belongs to `libstdc++-v3/config/abi/post/aarch64-linux-gnu`, so it is target-specific for the AArch64 GNU/Linux ABI baseline.
- It depends on the libstdc++ ABI-check tooling that reads baseline symbol files and compares them with symbols extracted from built shared libraries.
- The represented symbols come from libstdc++ and libsupc++ implementation areas: strings, streams, locales, facets, formatting, atomics, containers, exception runtime support, RTTI, allocation, and Itanium C++ ABI support.
- The version tags depend on libstdc++ and CXXABI version scripts. Any source implementation change must be coordinated with those scripts and with this baseline when it changes exported ABI.
- The object-size entries depend on target ABI details such as pointer size, vtable layout, RTTI layout, locale/facet object layout, and AArch64 code model assumptions.

## Risks

- Manual edits are high risk. The file is large, sorted, and exact; a single mangled-character, version-tag, or object-size typo can make ABI tests fail or hide a real ABI regression.
- The chunk starts in the middle of `std::__cxx11::basic_string<wchar_t>` exports. Whole-family completeness for that type cannot be assessed from this chunk alone.
- Demangled duplicate-looking entries are often distinct ABI symbols, especially constructors, destructors, thunks, old/new ABI namespace variants, and overloads differing only by allocator/openmode/rvalue-reference signatures.
- Object sizes are architecture-sensitive. Copying size fields from another target baseline would be wrong even if the symbol names match.
- `GLIBCXX_3.4.35` entries show newer ABI additions, including default-constructor constraint symbols, atomic wait/notify helpers, and format helpers. Removing or re-versioning these would break consumers built against newer libstdc++.
- The object tail contains many RTTI, vtable, VTT, typeinfo-name, facet-id, and guard-variable exports. These are easy to overlook because they are metadata rather than ordinary callable APIs, but they are part of the dynamic ABI contract.
- Old ABI (`std::basic_string`/`std::basic_stringstream`) and new ABI (`std::__cxx11::*`) symbols coexist. Treating one family as a replacement for the other would incorrectly drop compatibility symbols.

## Unresolved Cross-Chunk References

- Lines before 3514 contain the earlier part of this file, including the start of the `std::__cxx11::basic_string<wchar_t>` family that this chunk continues. Full per-file research must merge with the prior chunk to describe the complete function-symbol set.
- Source implementations for the listed exports live outside this baseline file. The chunk identifies ABI surface but not function bodies for strings, streams, locales, allocation, atomics, formatting, exceptions, RTTI, or vtables.
- Version-script definitions that assign `GLIBCXX_*` and `CXXABI_*` tags are not visible here. Cross-checking intentional version placement requires the relevant libstdc++/libsupc++ version maps.
- The ABI-check driver and symbol-extraction commands are outside this range. This chunk infers their use from the baseline format and directory placement.
