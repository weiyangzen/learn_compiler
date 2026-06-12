# Chunk Research: chunk_8e056685e98f_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc-linux-gnu/baseline_symbols.txt`  
Line range: 3456-6399

## Scope

This chunk is the second and final slice of the PowerPC GNU/Linux libstdc++ ABI baseline symbol file. It is not executable source code; it is data consumed by libstdc++ ABI checking tools to define the expected exported dynamic symbols, symbol sizes for objects, and symbol-version bindings for this target.

The range starts in the tail of `std::__cxx11::moneypunct<wchar_t, true>` destructor exports, then covers the C++11 ABI string and stringstream symbol surface, many locale/facet and iostream support symbols, long-double and `__float128` support, C++ runtime allocation/exception APIs, and finally the object-symbol section through the last line of the file. The file has exactly 6,399 lines in this checkout, so line 6,399 is the terminal baseline entry.

## Data Format and APIs

- Each function export line uses `FUNC:<mangled-symbol>@@<symbol-version>` or, for a small group of math aliases, an already versioned name such as `FUNC:acosl@GLIBCXX_3.4.3`.
- Each object export line uses `OBJECT:<size>:<mangled-symbol>@@<symbol-version>`, where the numeric field is the expected exported object size in bytes. Version-node sentinel entries use size `0` and no mangled symbol, for example `OBJECT:0:GLIBCXX_3.4.35`.
- The visible range contains 1,432 `FUNC` entries and 1,512 `OBJECT` entries.
- The public ABI described here spans `GLIBCXX_*`, `GLIBCXX_LDBL_*`, `CXXABI_*`, `CXXABI_LDBL_*`, and `CXXABI_TM_1` version namespaces.
- ABI checking depends on exact spelling, ordering, size fields, mangled names, and symbol versions. These lines are the API contract for dynamic linking compatibility on `powerpc-linux-gnu`, not declarations to be compiled.

## Function Symbol Coverage

- Lines 3456-3615 finish `std::__cxx11::moneypunct<wchar_t, true>` and then list the full exported member surface for `std::__cxx11::basic_string<char>`, including internal allocation/lifetime helpers, iterator constructors, `append`, `assign`, `insert`, `replace`, `reserve`, element access, operators, constructors, and destructors.
- Lines 3616 onward mirror the same C++11 `basic_string` surface for `wchar_t`.
- Later C++11 stream-buffer and stringstream exports cover `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for both `char` and `wchar_t`. These include move/string-taking constructors, allocator-aware constructors, `str()` setters/getters, virtual streambuf operations, and destructors.
- The chunk includes many `std::__try_use_facet<T>(std::locale const&)` instantiations for classic and `std::__cxx11` locale facets: `moneypunct`, `collate`, `messages`, `numpunct`, `time_get`, `money_get`, `money_put`, `time_put`, `ctype`, `codecvt`, `num_get`, and `num_put`.
- PowerPC long-double/IEEE-quad related exports appear under `std::__gnu_cxx_ldbl128` and `GLIBCXX_LDBL_*`, including `num_get`, `num_put`, `money_get`, `money_put`, `__try_use_facet` instantiations, `std::__convert_to_v<__float128>`, `std::from_chars`/`to_chars` overloads for `__float128`, and long-double math wrappers.
- Modern additions are represented by newer symbol versions, including C++17/C++20/C++23-era support: `basic_string_view` bridging for C++11 strings, char8_t codecvt/numeric-limit/typeinfo entries, filesystem error typeinfo, PMR resource typeinfo/vtables, floating `to_chars`/`from_chars`, format helpers, wait/notify helpers, `ios_base_library_init`, and `std::__syncbuf_get_mutex`.
- C++ runtime and support functions include aligned `operator new/delete` overloads, `__cxa_*` exception helpers, bad-allocation/exception throw helpers, `std::current_exception`, `std::rethrow_exception`, terminate/unexpected handlers, `std::future_category`, `std::generic_category`, `std::system_category`, `std::iostream_category`, RB-tree helpers, streambuf copy helpers, and concurrency support such as `notify_all_at_thread_exit`.

## Object Symbol Coverage

- The object section begins at line 4888 with version-node sentinel entries for all ABI version namespaces represented by the file.
- Fixed-size data exports include hash prime lists, locale/facet IDs, numeric limits constants, `ios_base` flag constants, `std::future_category`, global stream objects, and other runtime singleton-style data.
- Runtime type metadata entries are extensive: `typeinfo` (`_ZTI*`), typeinfo names (`_ZTS*`), vtables (`_ZTV*`), VTTs (`_ZTT*`), and guard variables (`_ZGV*`) for C++ ABI classes, libstdc++ exceptions, iostream classes, locale facets, `std::__cxx11` stream and locale classes, filesystem errors, PMR resources, codecvt specializations, and primitive type descriptors.
- The chunk records PowerPC pointer-size dependent object sizes, commonly `4`, `8`, `12`, `16`, `20`, `24`, `28`, `32`, `36`, `40`, `44`, `48`, `50`, `52`, `54`, `56`, `58`, `59`, `60`, `64`, `67`, `69`, `70`, `77`, `79`, `81`, and larger table sizes such as `1028`.
- The final entries are wide-stream VTT exports: `_ZTTSt13basic_istreamIwSt11char_traitsIwEE@@GLIBCXX_3.4` and `_ZTTSt13basic_ostreamIwSt11char_traitsIwEE@@GLIBCXX_3.4`.

## Control Flow

There is no runtime control flow in this file. The relevant "flow" is the sorted/grouped ABI inventory consumed by comparison tooling:

1. Function symbols appear first. This chunk starts after earlier chunks have already emitted many function entries.
2. The function section moves through C++11 string and stream families, locale/facet instantiations, general libstdc++ support routines, C++ ABI routines, and math/runtime wrappers.
3. The object section begins at line 4888 and continues to EOF, starting with version-node sentinel objects and then grouping exported object metadata and data symbols by mangled-name order.
4. ABI tests compare an actual built shared library against this expected list. Additions, removals, renames, size changes, or version changes are observable even though no code branches execute here.

## State

- The file encodes target-specific persistent ABI state: which symbols are exported, which symbol version each export belongs to, and expected object sizes for the PowerPC GNU/Linux build.
- C++11 dual-ABI state is prominent. Many entries use the `std::__cxx11` namespace and `GLIBCXX_3.4.21` or later symbol versions, indicating the post-GCC-5 C++11 ABI surface alongside older `std::` facets and streams.
- Long-double ABI state is explicit through `GLIBCXX_LDBL_*` and `CXXABI_LDBL_*` versions. On PowerPC this is especially sensitive because long-double representation and `__float128` compatibility are target ABI concerns.
- Object sizes reflect this target's data model and ABI layout. They must not be generalized to 64-bit PowerPC, x86, or other libstdc++ baseline files.
- Version-node sentinel entries preserve the set of exported version namespaces even when they are not ordinary data objects.

## Dependencies

- Generated and maintained as part of libstdc++ ABI baselines under `libstdc++-v3/config/abi/post/powerpc-linux-gnu`.
- Consumed by libstdc++ ABI checking infrastructure, typically comparing `nm`/symbol-dump output from a built `libstdc++.so` and C++ ABI runtime objects against this checked-in baseline.
- Depends on GNU symbol versioning semantics: `@@` default-version binding, `@` non-default version references for the visible math alias group, and version-node entries.
- Depends on C++ name mangling and ABI conventions for constructors/destructors (`C1`, `C2`, `D0`, `D1`, `D2`), RTTI (`_ZTI`, `_ZTS`), vtables (`_ZTV`), VTTs (`_ZTT`), guard variables (`_ZGV`), and standard-library namespaces.
- Indirectly reflects libstdc++ implementation headers and source files for strings, streams, locales, filesystem, PMR, format, charconv, exceptions, threads, and ABI support, but this chunk does not identify source definitions for each symbol.

## Risks and Fragile Points

- Any edit to a mangled name, version suffix, entry prefix, object size, or ordering can cause ABI-check failures or hide a real ABI break.
- The range starts mid-family: the first visible entries are only the destructors for `std::__cxx11::moneypunct<wchar_t, true>`, while that class's constructors and initialization functions are immediately before the chunk.
- Demangled names are useful for research, but the file itself must remain mangled. Replacing mangled entries with demangled text would destroy the baseline.
- Object sizes are target-specific. Updating them based on a different architecture or word size would corrupt the PowerPC GNU/Linux contract.
- Newer symbol versions such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.32`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, `CXXABI_1.3.14`, and `CXXABI_1.3.15` represent recent ABI additions. Removing or back-versioning them would affect binaries built against newer libstdc++ exports.
- The `GLIBCXX_LDBL_*` and `CXXABI_LDBL_*` entries are easy to overlook because they are interleaved with ordinary libstdc++ and CXXABI entries, but they are part of the target ABI surface.
- Some entries are version-node sentinels rather than ordinary symbols. They should not be interpreted as missing names or malformed records.

## Unresolved Cross-Chunk References

- Lines before 3456 contain the beginning of this file's function section, including earlier `std::__cxx11::moneypunct<wchar_t, true>` members and all preceding ABI exports.
- Per-file conclusions need the earlier chunk to describe the complete symbol inventory, total version distribution, and any ordering relationship between pre-3456 functions and this tail section.
- The generating scripts, ABI-check commands, and policy for accepting intentional baseline changes are outside this file range.
- This report cannot map every mangled symbol back to its implementation translation unit; that requires cross-referencing libstdc++ source and build outputs beyond the baseline data file.
