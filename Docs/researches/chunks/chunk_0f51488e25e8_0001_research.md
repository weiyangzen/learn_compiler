# Chunk Research: chunk_0f51488e25e8_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/amd64/baseline_symbols.txt`
Line range: 1-3507

## Scope

This chunk is the first 3507 lines of the libstdc++ ABI baseline for the `i386-solaris/amd64` target. It is not C++ implementation code; it is a generated/reference symbol inventory used by libstdc++ ABI checks to decide which exported dynamic symbols and GNU symbol versions are expected for this Solaris AMD64 configuration.

Every visible entry in this range is a `FUNC:` record. The records contain Itanium C++ ABI mangled names plus a default symbol-version suffix such as `@@GLIBCXX_3.4.21` or `@@CXXABI_1.3.8`. The chunk starts at `FUNC:_ZGIW3std@@GLIBCXX_3.4.35` and ends mid-run of `std::__cxx11::basic_string<wchar_t, ...>` constructors at `FUNC:_ZNSt7__cxx1112basic_stringIwSt11char_traitsIwESaIwEEC1ESt16initializer_listIwERKS3_@@GLIBCXX_3.4.21`.

## APIs And ABI Surface

- The chunk lists 3507 function exports: 3424 under `GLIBCXX_*` versions and 83 under `CXXABI_*` versions.
- C++ ABI runtime exports include `__cxxabiv1` RTTI type-info destructors and matching/cast helpers, `std::type_info` helpers, exception pointer operations, `bad_array_length`, `bad_array_new_length`, `nested_exception`, and transactional-memory clone symbols for standard exceptions.
- GNU extension and support exports include `__gnu_debug` safe iterator/container hooks, `__gnu_parallel::Settings`, `__gnu_cxx` atomic helpers, pool allocator helpers, `stdio_sync_filebuf`, and `__verbose_terminate_handler`.
- Core standard-library exports cover old ABI `std::string`/`std::wstring` symbols (`Ss` and `SbIw...`) and new ABI `std::__cxx11::basic_string<char/wchar_t>` symbols. These include constructors, destructors, assignment, append/insert/replace/erase, capacity, element access, C++20 `starts_with`/`ends_with`, string-view conversion, and internal helpers such as `_M_create`, `_M_mutate`, `_M_dispose`, and `_M_local_data`.
- I/O exports cover `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_streambuf`, `basic_filebuf`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`, for both narrow and wide character instantiations.
- Locale/facet exports include `ctype`, `codecvt`, `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, and their `*_byname` variants, with both old-string ABI and `std::__cxx11` variants.
- Filesystem exports are prominent: 280 visible records reference `std::filesystem`, covering `path`, `directory_iterator`, `recursive_directory_iterator`, status/query operations, symlink and hard-link operations, copy/remove/rename, canonical/relative/proximate path functions, `filesystem_error`, and dual old/new ABI path/error overloads.
- Newer library areas visible in this chunk include `std::chrono` timezone database/time-zone functions, `std::pmr` memory resources and pool resources, `std::condition_variable`, `condition_variable_any`, `std::future` internals, regex errors, error categories, codecvt UTF-8/UTF-16 facets, and shared-pointer internals used by filesystem iterators.

## Versioning Shape

The visible symbol versions range from the original `GLIBCXX_3.4` baseline through `GLIBCXX_3.4.35`, and from `CXXABI_1.3` through `CXXABI_1.3.17`.

Major visible clusters:

- `GLIBCXX_3.4`: 1579 entries, mostly original iostream, locale, old string, strstream, and basic support symbols.
- `GLIBCXX_3.4.21`: 947 entries, dominated by the dual ABI rollout for `std::__cxx11` strings, locales, streams, exceptions, and move/swap additions.
- `GLIBCXX_3.4.26`: 369 entries, heavily filesystem and string-view/path integration.
- `GLIBCXX_3.4.35`: 53 entries, including namespace initializer symbols, C++20 string prefix/suffix checks, `__cow_string`, allocator-constrained default constructors, and const debug-container compatibility functions.
- `CXXABI_*`: 83 entries, mostly ABI runtime, RTTI, exception propagation, and newer exception-pointer cast/reference-count helpers.

## Control Flow

There is no executable control flow in this file. At build/test time, libstdc++ ABI tooling treats the file as ordered data:

- The built shared library's exported symbols are collected for the target.
- Collected symbols are normalized into the same `TYPE:mangled@@VERSION` form.
- The normalized export set is compared against this baseline.
- Missing, extra, or differently versioned symbols indicate an ABI regression, intentional ABI addition requiring baseline update, or target/toolchain mismatch.

The line order is semantically useful for review and reproducibility but the effective behavior is set membership plus exact version binding. The chunk boundary is arbitrary and splits a long contiguous run of `std::__cxx11::basic_string<wchar_t>` symbols.

## State And Invariants

- Each line encodes one expected exported function symbol for Solaris AMD64 libstdc++.
- The `FUNC:` prefix is the symbol kind; no object/data symbols are visible in this chunk.
- The `@@` suffix marks the default exported version for the symbol. Changing this suffix is an ABI-affecting change even when the mangled name is unchanged.
- Old string ABI symbols and `std::__cxx11` symbols coexist. This is deliberate dual-ABI state; removing either side can break already-built consumers.
- Many symbols expose template instantiation internals and private implementation helpers because they are part of the historical dynamic ABI. Their names should not be treated as freely refactorable implementation details once exported.
- Constructors/destructors appear in Itanium ABI variants (`C1`, `C2`, `D0`, `D1`, `D2`), and all relevant variants must remain consistently exported/versioned.

## Dependencies

- The file depends on GCC/libstdc++ ABI generation scripts and the platform's linker symbol-version support; it is consumed by libstdc++ ABI compatibility tests, not by normal library compilation.
- Symbol names are produced from libstdc++ and libsupc++ implementation sources, headers, explicit template instantiations, and version scripts.
- The ABI namespace and version tags depend on libstdc++ configuration for Solaris AMD64, including dual ABI settings, C++ ABI runtime integration, filesystem availability, threading support, locale backends, and target-specific symbol version maps.
- Correct interpretation of mangled names depends on the Itanium C++ ABI mangling scheme used by GCC on this target.

## Risks

- Editing this baseline without a corresponding intentional ABI change can mask a real regression in exported symbols.
- Removing a seemingly internal symbol can still be ABI-breaking because many private libstdc++ helper symbols have been exported historically and are expected by existing binaries.
- Dual ABI entries are easy to confuse: old ABI `std::string` symbols and `std::__cxx11::basic_string` symbols often represent parallel APIs with different version tags.
- The chunk contains recently added `GLIBCXX_3.4.35` entries. Version bumps must stay coordinated with version scripts and adjacent target baselines.
- Filesystem and chrono symbols depend on OS/runtime facilities; target-specific availability differences are expected, so copying entries across platform baselines can create false ABI expectations.
- Because this chunk is only function symbols, any complete ABI review must also account for object symbols, TLS symbols, weak symbols, and later lines outside this range.

## Unresolved Cross-Chunk References

- The file continues after line 3507; this chunk ends in the middle of the `std::__cxx11::basic_string<wchar_t>` constructor/export cluster.
- Later chunks are needed to cover the remaining string methods, non-function symbol kinds if present, version-node records if present, and any trailing metadata.
- The implementation bodies for these exports live throughout libstdc++ and libsupc++, not in this baseline file.
- Full ABI validation requires comparing this chunk with the matching version scripts and generated symbol output for the Solaris AMD64 build.
