# Chunk Research: chunk_c08c92998c77_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390x-linux-gnu/baseline_symbols.txt`
Line range: 1-3455

## Scope

This chunk is the opening slice of the s390x Linux GNU libstdc++ ABI baseline symbol list. It contains 3,455 exported function-symbol records and no variables, aliases, or comments. Every visible line has the form:

`FUNC:<mangled-symbol>@@<version>` or, for non-default historical symbol versions, `FUNC:<mangled-symbol>@<version>`.

The range starts at the first symbol in the file, `FUNC:_ZGIW3std@@GLIBCXX_3.4.35`, and ends at `FUNC:_ZNSt7__cxx1110moneypunctIwLb1EEC2Em@@GLIBCXX_3.4.21`. The next chunk continues the same `std::__cxx11::moneypunct<wchar_t, true>` group and then enters `std::__cxx11::basic_string<char>` mutating internals.

## APIs And ABI Surface

- The chunk records public ABI, not implementation. Its main API role is to define expected exported symbols for the libstdc++ shared library on s390x-linux-gnu.
- All 3,455 entries are `FUNC` symbols.
- Version tags visible in this range span old and new libstdc++/C++ ABI epochs: `GLIBCXX_3.4`, `GLIBCXX_3.4.1` through selected later versions up to `GLIBCXX_3.4.35`, `GLIBCXX_LDBL_3.4`, `GLIBCXX_LDBL_3.4.7`, `GLIBCXX_LDBL_3.4.10`, and `CXXABI_1.3` through selected later `CXXABI_1.3.x` tags.
- The most frequent versions in this slice are `GLIBCXX_3.4` with 1,610 entries, `GLIBCXX_3.4.21` with 700 entries, `GLIBCXX_3.4.26` with 356 entries, and `GLIBCXX_LDBL_3.4` with 184 entries.
- Major C++ ABI families include `__cxxabiv1` RTTI helpers, `std::type_info`, exception base classes, `std::exception_ptr`, and `bad_array_new_length`/`bad_array_length`.
- Transactional memory clone symbols appear at the start through `_ZGTt...` entries for `std::exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors/`what()` members.
- libstdc++ extension families include `__gnu_debug` safe iterator/container bookkeeping, `__gnu_parallel::Settings`, `__gnu_cxx` atomic helpers, pool allocators, verbose terminate handling, and `stdio_sync_filebuf`.
- Standard library families include old ABI `std::string`/`std::wstring` (`std::string` mangled as `Ss`, `std::basic_string<wchar_t>` mangled as `SbIw...`) and new ABI `std::__cxx11::basic_string`/string stream/locale symbols.
- Filesystem API coverage is substantial: path queries and mutators, directory iterators, recursive directory iterators, `filesystem_error`, and non-member operations such as `copy`, `copy_file`, `remove`, `remove_all`, `rename`, `status`, `canonical`, `weakly_canonical`, `relative`, `proximate`, `space`, and symlink/hard-link functions. Both old path ABI and `std::filesystem::__cxx11` path variants are visible.
- Locale/facet API coverage includes `ctype`, `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `time_get`, `time_put`, and internal facet caches for both `char` and `wchar_t`.
- s390x long-double ABI coverage is visible through `std::__gnu_cxx_ldbl128` numeric and money facets. These expose `__float128`-related overloads under `GLIBCXX_LDBL_*` version namespaces.
- Modern C++ library additions in this range include `std::pmr` memory resources, `std::chrono` time-zone database and clock APIs, `std::condition_variable`, `std::thread`, futex helpers, `std::filesystem`, and C++20 string APIs such as `starts_with`, `ends_with`, string-view conversions, and string-stream `view()`.

## Control Flow

There is no executable control flow in this chunk. The file is a declarative ABI baseline consumed by libstdc++ ABI checking infrastructure.

The effective workflow around this file is external:

- Build or test infrastructure extracts symbols from a produced libstdc++ shared object for the target.
- Extracted symbols are compared against this baseline for expected name, kind, and symbol-version compatibility.
- A missing baseline symbol can indicate an ABI regression; a new unrecorded symbol can indicate an intentional ABI addition, configuration drift, or an accidental export.
- Default-version markers (`@@`) and non-default historical markers (`@`) affect dynamic linker compatibility expectations and must be preserved exactly.

Within this chunk, ordering is lexical/ABI-list ordering rather than runtime execution order. Adjacent symbols are often members of the same class or overload family, but there are no branches, loops, calls, or direct data transformations.

## State And Data Effects

- The chunk mutates no runtime state and defines no storage in compiled code.
- Its state is repository metadata: the expected ABI contract for `libstdc++.so` on s390x-linux-gnu.
- The symbol version suffix is semantically important state. It records when an ABI entry became available and whether it is the default symbol version.
- Repeated C1/C2 constructor symbols and D0/D1/D2 destructor symbols reflect Itanium C++ ABI entry points and are intentional distinct ABI records.
- Old and new ABI families coexist. For example, `std::string`/`std::wstring` COW-era symbols and `std::__cxx11::basic_string` SSO/new-ABI symbols both appear, preserving dual ABI compatibility.
- The chunk includes architecture/configuration-specific ABI shape for s390x, especially long-double facets under `GLIBCXX_LDBL_*` and newer `GLIBCXX_3.4.35` additions such as `std::__cow_string`, C++20 string predicates, and newer clock symbols.

## Dependencies

- The file depends on the libstdc++ ABI checking conventions used under `libstdc++-v3/config/abi/post/<target>/baseline_symbols.txt`.
- Symbol names follow the Itanium C++ ABI mangling scheme and GNU symbol versioning syntax.
- Version namespaces depend on libstdc++ version scripts and C++ ABI version scripts that assign exports to `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*`.
- The visible API families depend on many libstdc++ implementation areas outside this file: exception handling, RTTI, debug containers, allocators, locale/facet implementation, iostreams, filesystem, chrono, threads, condition variables, PMR, and old/new string ABIs.
- ABI consumers depend on linker and dynamic loader behavior for default (`@@`) versus non-default (`@`) version bindings.
- The baseline is target-specific. Porting or comparing it to another architecture requires accounting for s390x ABI choices, especially long-double and platform filesystem/thread support.

## Risks And Invariants

- Symbol spelling is the core invariant. Any mangled-name change, missing prefix, changed namespace, or altered overload signature changes the ABI record.
- Version tags are equally critical. Moving a symbol from one `GLIBCXX_*`/`CXXABI_*` version to another, or changing `@@` to `@`, can break ABI compatibility even if the demangled function name is unchanged.
- Constructors and destructors must not be deduplicated by a naive parser. `C1`, `C2`, `D0`, `D1`, and `D2` entries are separate ABI entry points.
- Old ABI and new ABI symbols must remain side by side where present. Removing old `Ss`/`SbIw...` entries or new `std::__cxx11` entries would break different classes of client binaries.
- The `GLIBCXX_LDBL_*` entries are configuration-sensitive. They should not be treated as generic duplicates of ordinary `num_get`, `num_put`, `money_get`, or `money_put` facets.
- The chunk boundary is not semantically aligned. It cuts through the `std::__cxx11::moneypunct<wchar_t, true>` constructor/destructor cluster; the matching destructor entries continue immediately after line 3455.
- Because this is a generated or mechanically maintained baseline, manual edits are high risk unless paired with an intentional ABI change and target-specific symbol regeneration.
- A text-only review cannot prove that implementations still match these symbols; it only identifies the ABI contract recorded by this source slice.

## Unresolved Cross-Chunk References

- The remainder of the baseline file is outside this chunk, including the continuation of `std::__cxx11::moneypunct<wchar_t, true>` immediately after line 3455.
- Later chunks are needed to see the rest of `std::__cxx11::basic_string`, containers, algorithms, iostream globals, data/object symbols if any, vtables/typeinfo objects, and remaining ABI families.
- The version scripts or generation tooling that produced these records are outside this file range.
- The ABI test harness that consumes this baseline is not visible in this chunk.
- The implementation definitions for all exported symbols are elsewhere in libstdc++ and libsupc++; this chunk cannot resolve behavior, exception guarantees, locking behavior, filesystem semantics, or locale data handling.
- Whether every visible `GLIBCXX_3.4.35` symbol is intentionally new for this target requires comparison with the release/version-script context outside this chunk.
