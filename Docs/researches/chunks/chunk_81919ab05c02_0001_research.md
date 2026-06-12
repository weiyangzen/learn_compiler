# Chunk Research: chunk_81919ab05c02_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64le-linux-gnu/baseline_symbols.txt`  
Line range: 1-3259

## Scope And Role

This chunk is the opening segment of the PowerPC64 little-endian GNU/Linux libstdc++ ABI baseline. It is not implementation code; it is a sorted symbol manifest used by the libstdc++ ABI testsuite to compare the exported dynamic symbols of a freshly built library against the platform baseline.

All 3,259 visible records are `FUNC:` entries. Each line records an exported function-like dynamic symbol and its ELF symbol-version binding, for example `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@CXXABI_1.3`, `@@GLIBCXX_LDBL_3.4`, or `@@GLIBCXX_IEEE128_3.4.29`. Some entries use a single `@` version suffix instead of the default `@@` form, preserving compatibility aliases for older symbol versions.

The chunk covers early sorted mangled names through the beginning of `std::invalid_argument` and PowerPC floating-point compatibility namespaces. Major symbol families visible here include C++ ABI runtime type information helpers, transactional-memory thunks for exception classes, debug-mode safe iterator/container internals, GNU extension allocators and file buffers, classic and C++11 string ABIs, filesystem APIs, locale facets, codecvt UTF conversion facets, chrono time-zone APIs, iostream extraction/insertion APIs, exception classes, and PowerPC long-double / IEEE 128-bit floating-point facet symbols.

## APIs And Entry Points

- ABI baseline format entries: each visible line follows `FUNC:<mangled-symbol><version-suffix>`. There are no object-size fields in this chunk because no `OBJECT:` or `TLS:` entries appear in lines 1-3259.
- C++ ABI runtime exports under `__cxxabiv1`: destructors and virtual helper methods for `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer/function/member type info, enum/array/fundamental type info, and catch/upcast/dynamic-cast support. These are versioned mainly under `CXXABI_1.3`.
- Transaction-safe entry points prefixed `_ZGTt`: duplicated ABI exports for transactional-memory compatible `std::exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors/`what()` methods. They are mostly versioned under `GLIBCXX_3.4.22` or `CXXABI_1.3.10`.
- GNU extension APIs: `__gnu_cxx::__atomic_add`, `__exchange_and_add`, pool allocator internals, `stdio_sync_filebuf` methods for `char` and `wchar_t`, and verbose terminate / freeres helpers.
- Debug-mode support APIs: `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_local_iterator_base`, and `_Safe_unordered_container_base` attach/detach/swap/revalidate helpers, including newer const-qualified overloads at `GLIBCXX_3.4.35`.
- Parallel-mode settings: `__gnu_parallel::_Settings::get` and `set`.
- Standard library APIs: old-ABI `std::basic_string` (`Ss`, `SbIw...`), C++11 ABI `std::__cxx11::basic_string`, stringbuf/stringstream `str()` overloads, filesystem `path` and iterator APIs, locale and money/time facets, codecvt UTF conversion facets, hash specializations, chrono time-zone APIs, iostream classes and operators, and standard exception constructors/destructors.
- PowerPC-specific floating-point compatibility APIs: `std::__gnu_cxx_ldbl128::*` and `std::__gnu_cxx_ieee128::*` locale facets and stream insertion/extraction/hash hooks under `GLIBCXX_LDBL_*` and `GLIBCXX_IEEE128_*`.

## Control Flow

There is no runtime control flow in this file. The effective control flow is external:

1. A libstdc++ shared object is built for the configured target.
2. `scripts/extract_symvers` runs `readelf --symbols` on the library, filters `.dynsym` entries, removes local/undefined and toolchain housekeeping symbols, converts function/object/TLS records into this line-oriented format, sorts, and de-duplicates them.
3. The ABI testsuite parses both the extracted symbol file and this checked-in baseline. In `testsuite_abi.cc`, `symbol::init` classifies `FUNC`, `OBJECT`, or `TLS`, extracts optional object/TLS sizes, splits the raw mangled name from the `@`/`@@` symbol version, and demangles the name for diagnostics.
4. The comparison logic reports added, removed, or incompatible-version symbols relative to this baseline.

Within the visible records, ordering is lexicographic by extracted symbol text, not by C++ subsystem. That is why unrelated APIs can sit near each other when their mangled names share prefixes.

## State And Invariants

- The baseline is target-specific state for `powerpc64le-linux-gnu`; it should reflect the ABI surface expected for that target, including PowerPC long-double and IEEE 128-bit compatibility exports.
- Every line in this chunk is a function symbol. The ABI parser therefore does not consume size fields in this span.
- Symbol version suffixes are semantically part of the ABI. Changing `GLIBCXX_3.4.N`, `CXXABI_1.3.N`, `GLIBCXX_LDBL_*`, or `GLIBCXX_IEEE128_*` on an existing symbol is an ABI change, not a cosmetic edit.
- `@@` denotes the default version for a symbol name. Single-`@` entries preserve non-default compatibility versions where older clients may bind to historical implementations.
- The chunk includes both old and C++11 string ABI exports. The coexistence of `std::basic_string` old-ABI manglings such as `Ss` and `std::__cxx11::basic_string` manglings is intentional dual-ABI state.
- Several APIs appear in char and wchar variants, or old ABI and `__cxx11` variants. These pairs should be treated as independent exported ABI commitments.
- Floating-point variants are not generic duplicates. `GLIBCXX_LDBL_*` and `GLIBCXX_IEEE128_*` symbols expose PowerPC-specific long-double / IEEE 128-bit ABI compatibility paths.

## Dependencies

- ELF symbol extraction depends on GNU `readelf` or the Solaris fallback script, shell filtering, `awk`, `sort`, and `uniq`.
- ABI parsing and comparison depend on `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi.cc` and its `testsuite_abi.h` declarations.
- Build configuration wires `scripts/extract_symvers` from `scripts/extract_symvers.in` through `configure.ac`.
- Symbol-version names come from libstdc++/libsupc++ version scripts and source annotations outside this baseline file.
- Exported functions correspond to implementations across libsupc++ and libstdc++ sources: exception/runtime type-info support, debug containers, parallel mode, allocators, locale facets, filesystem, chrono, strings, streams, codecvt, and PowerPC floating-point compatibility code.
- The baseline depends on target configuration options such as hosted libstdc++, symbol versioning, dual ABI, wchar support, filesystem support, chrono/time-zone support, and PowerPC long-double compatibility settings.

## Risks And Edge Cases

- Manual edits to a baseline can hide real ABI regressions or create false test failures. This file should normally be regenerated from a known-good target build rather than hand-curated line by line.
- Sorting and locale are part of reproducibility. `extract_symvers` forces `LC_ALL=C` and `LANG=C`; using a different ordering can perturb baselines even when the ABI did not change.
- Single-`@` compatibility aliases are easy to miss during review but are important for preserving old-version bindings.
- The visible chunk contains new-looking exports such as `GLIBCXX_3.4.35` string `starts_with`/`ends_with` and debug const-overload symbols. Adjacent chunks may contain related object/vtable/typeinfo records needed to fully validate those APIs.
- The ABI meaning of mangled names is opaque without demangling. Reviewers should not infer source-level signatures solely from abbreviated manglings such as `Ss`, `Si`, `So`, or `Sd` unless demangled by tooling.
- PowerPC float compatibility symbols can look duplicative beside ordinary locale and iostream symbols. Removing or collapsing them would affect binaries built against long-double or IEEE 128-bit variants.
- This line range ends mid-family near standard exception and floating-point facet exports, so counts and family coverage are incomplete for the whole file.

## Unresolved Cross-Chunk References

- Lines after 3259 continue the same baseline and likely include the rest of `std::__gnu_cxx_ldbl128`, additional standard library functions, object symbols, TLS symbols, vtables, typeinfo, and version-node coverage.
- The version-script definitions that assign each symbol to `GLIBCXX_*`, `CXXABI_*`, `GLIBCXX_LDBL_*`, and `GLIBCXX_IEEE128_*` are outside this chunk.
- Implementations for the exported APIs are spread across libstdc++ and libsupc++ source files; this chunk only records their exported ABI names.
- The ABI testsuite comparison policy, known compatible version list, and diagnostics are external to this file in `testsuite_abi.cc`.
- The generated baseline for other targets may differ substantially; conclusions here are scoped only to `powerpc64le-linux-gnu`.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
