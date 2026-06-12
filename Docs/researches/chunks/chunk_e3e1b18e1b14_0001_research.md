# Chunk Research: chunk_e3e1b18e1b14_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/baseline_symbols.txt`
Line range: 1-3507

## Purpose And Format

This chunk is the first 3507 lines of the SPARC Solaris libstdc++ ABI baseline symbol list. It is not executable code; it is a generated/maintained ABI contract consumed by libstdc++ ABI comparison tooling. Every line in this range is a `FUNC:` record with an ELF/C++ mangled symbol name and a version node suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, or `@@CXXABI_1.3`.

The line shape is:

```text
FUNC:<mangled-symbol>@@<version-node>
```

No variables, object symbols, TLS symbols, weak-object records, comments, or section markers appear in this chunk.

Observed counts in this range:

- 3507 total records, all with kind `FUNC`.
- 3424 `GLIBCXX_*` records and 83 `CXXABI_*` records.
- The largest version-node groups are `GLIBCXX_3.4` with 1579 records, `GLIBCXX_3.4.21` with 947 records, and `GLIBCXX_3.4.26` with 369 records.
- `GLIBCXX_3.4.35` appears 53 times, mainly for namespace marker/compatibility entries, debug safe-sequence const overloads, old/new string `starts_with` and `ends_with`, and other recent exported additions.

## API Surface Visible In This Chunk

This chunk exposes 3507 function ABI entries. The entries are mostly sorted by mangled name and cover libstdc++ and C++ ABI surfaces including:

- Transactional clone/runtime variants near the start, including `std::logic_error`, `std::runtime_error`, and base exception `what()`/destructor entries with `GLIBCXX_3.4.22` and `CXXABI_1.3.10` tags.
- Namespace-marker/compatibility entries for `std` and `std::compat` at `GLIBCXX_3.4.35`.
- C++ ABI RTTI internals under `__cxxabiv1`, including class, pointer, pointer-to-member, array, function, enum, fundamental, single-inheritance, and vmi type-info destructors and virtual hooks.
- Debug-mode iterator and sequence bookkeeping under `__gnu_debug`, including safe iterator attach/detach, safe sequence detach/revalidate/swap, and unordered-container safe iterator support.
- GNU extension internals under `__gnu_cxx`, including atomic add/exchange helpers, pool allocator internals, stdio-backed file buffers for `char` and `wchar_t`, verbose terminate handling, and free-list helpers.
- Old ABI copy-on-write string symbols for `std::string` and wide string aliases (`Ss`, `SbIw...`), including accessors, search/comparison functions, mutation, constructors, destructors, assignment, and representation internals.
- New C++11 ABI string symbols under `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`, including allocator plumbing, SSO/local-data internals, `string_view` conversions, C++20 `starts_with`/`ends_with`, and constructor overloads.
- Stream and stream-buffer APIs for narrow and wide streams: `basic_ios`, `istream`, `ostream`, file streams, string streams, `basic_streambuf`, `basic_filebuf`, sentry types, extraction/insertion helpers, seek/tell, read/write, pback, underflow, overflow, sync, and swap/move additions.
- Locale, facet, and formatting APIs: `ctype`, `codecvt`, `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, facet caches, by-name facets, and both old ABI and `std::__cxx11` variants.
- Filesystem APIs introduced around `GLIBCXX_3.4.26`, including `path`, `directory_iterator`, `recursive_directory_iterator`, `filesystem_error`, path operations, status/query operations, copy/remove/rename, current/temp directory path, timestamps, symlinks, permissions, and dual old/new ABI path/string variants.
- Concurrency and utility APIs such as `condition_variable`, `condition_variable_any`, `this_thread::__sleep_for`, `future_error`, future state internals, shared pointer helpers used by filesystem iterators, PMR resources, random device internals, chrono timezone database accessors, and exception pointer ABI entries.

Version tags visible in this chunk include `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`. The dominant nodes in this range are `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_3.4.26`, reflecting original ABI, C++11 dual-ABI symbols, and filesystem/string-view-era additions.

## Control Flow

There is no runtime control flow in this file chunk. The effective control flow is in downstream ABI validation tools: they read each record, parse the symbol kind (`FUNC`), symbol identity, and version node, then compare the built shared library's exported symbols against this baseline.

The ordering is meaningful as a stable baseline artifact. Within this chunk the sequence begins with transactional clones and low-level ABI/debug/GNU-extension functions, moves through const member functions and locale facets, then into non-const constructors/mutators for strings, streams, filesystem, exception, locale, and allocator-related classes. The chunk ends mid-family in `std::__cxx11::basic_string<wchar_t>` constructor/mutator records, so later lines are required for a complete view of that type and the rest of the file's symbol categories.

The source file has 6041 total lines; this chunk covers only lines 1-3507. The requested range therefore captures the beginning and middle of the symbol stream, not the complete ABI baseline.

## State And Invariants

The state encoded here is the expected public ABI for libstdc++ on SPARC Solaris:

- Symbol kind is always `FUNC` in this range.
- Each record binds exactly one mangled symbol to exactly one version node.
- The baseline preserves old and new ABI forms side by side, especially old copy-on-write string names and `std::__cxx11` names.
- Several symbols are intentionally implementation-detail exports, such as `_M_*`, `_S_*`, facet cache methods, debug iterator internals, exception pointer internals, and filesystem directory stack shared-pointer helpers.
- Version nodes carry compatibility meaning. Moving a symbol to a different version node or removing one can break ABI checks even if source-level APIs still compile.

This chunk includes both public standard-library APIs and exported implementation support functions. Consumers should treat both as ABI-relevant because the baseline file does.

## Dependencies

This chunk depends on GCC/libstdc++ ABI conventions rather than local executable code:

- It uses Itanium C++ ABI mangling for C++ names, even on the SPARC Solaris target baseline.
- It depends on GNU symbol versioning names `GLIBCXX_*` and `CXXABI_*`.
- It mirrors libstdc++ implementation namespaces and ABI namespaces including `std`, `std::__cxx11`, `std::filesystem`, `std::pmr`, `std::chrono`, `__gnu_cxx`, `__gnu_debug`, and `__cxxabiv1`.
- It is likely consumed by libstdc++ ABI tests and update scripts under the surrounding `config/abi` and testsuite infrastructure, which need full-file context to compare target exports.

## Risks

- Accidental manual edits are high risk: a one-character change in a mangled name or version node can produce false ABI regressions or mask a real ABI change.
- The chunk is platform-specific. Reusing it for a non-SPARC-Solaris target would create incorrect ABI expectations.
- The file contains many implementation-detail symbols that may look private but are still part of the exported baseline. Removing or reclassifying them requires ABI review.
- Dual ABI entries are easy to misinterpret. Old `Ss`/`Sb...` string symbols and `std::__cxx11::basic_string` symbols coexist intentionally.
- The range ends mid-symbol-family, so any analysis limited to this chunk can underreport constructors/destructors, vtables/typeinfo/object records, or later version-node coverage found after line 3507.

## Unresolved Cross-Chunk References

- Lines after 3507 are needed to complete the `std::__cxx11::basic_string<wchar_t>` family that is cut off at the end of this chunk.
- Later chunks are needed to identify whether non-`FUNC` records such as object, typeinfo, vtable, TLS, or weak symbols appear elsewhere in the same baseline file.
- Full-file context is needed to determine duplicate symbol/version pairs, cross-family ordering assumptions, and whether every class family represented here has matching destructor/typeinfo/object records later.
- Surrounding GCC ABI tooling is needed to confirm the exact parser expectations for ordering, duplicate handling, and whether this baseline is generated from `make new-abi-baseline` or manually curated for Solaris.
