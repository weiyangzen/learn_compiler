# Chunk Research: chunk_d21139c8139b_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/32/baseline_symbols.txt`  
Line range: 1-3455

## Scope and Role

This chunk is the first 3,455 lines of the 32-bit PowerPC64 GNU/Linux libstdc++ ABI baseline.  It is not executable source code; it is a generated/maintained ABI contract listing exported dynamic symbols that the libstdc++ testsuite compares against a freshly built library for this target configuration.

Every line in this range is a `FUNC:` record.  There are no `OBJECT:`, `TLS:`, size annotations, comments, or directives in this chunk.  The entries encode mangled C++ symbol names plus ELF symbol-version tags, mostly using default-version `@@` syntax, with a small set of compatibility/non-default `@` entries retained for older ABI spellings.

The chunk covers major early sorted portions of the exported function-symbol namespace: C++ module initializers, transactional-memory exception clones, C++ ABI RTTI helper destructors and query functions, GNU extension/debug helper APIs, classic and C++11 string symbols, filesystem const/member APIs, locale facets, iostream/filebuf/fstream/istream/ostream APIs, futures/threading/system-error pieces, and the opening of the `std::__cxx11::moneypunct` constructor group.  The file continues after line 3455 with the rest of that group and subsequent `std::__cxx11::basic_string` non-const/member symbols.

## Visible APIs and Symbol Families

- Module support: lines 1-2 export initializers for module `std` and `std.compat` at `GLIBCXX_3.4.35`.
- Transactional-memory clones: lines 3-71 expose `_ZGTt...` transaction clone symbols for `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception constructors/destructors/`what()` methods.  These are split between `CXXABI_1.3.10` and `GLIBCXX_3.4.22`.
- C++ ABI RTTI internals: the `__cxxabiv1` entries include destructors for enum, array, class, pointer, pointer-to-member, function, single-inheritance, virtual-multiple-inheritance, and fundamental type-info classes, plus const virtual helpers such as `__do_catch`, `__do_upcast`, `__do_dyncast`, `__do_find_public_src`, `__is_pointer_p`, and `__is_function_p`.
- GNU implementation namespaces: `__gnu_norm::_List_node_base`, `__gnu_debug::_Safe_iterator_base`, `_Safe_sequence_base`, `_Safe_local_iterator_base`, `_Safe_unordered_container_base`, `__gnu_parallel::_Settings`, and `__gnu_cxx` atomic/pool/filebuf/verbose-terminate/free-list helpers are part of the exported ABI.
- Legacy strings: `std::basic_string` aliases using manglings such as `Ss` and `SbIw...` cover const queries, mutation helpers, representation helpers (`_Rep`), C++20-style `starts_with`/`ends_with`, conversion to `basic_string_view`, and older copy-on-write implementation internals.
- Filesystem: both `std::filesystem` and `std::filesystem::__cxx11` symbols are present for `filesystem_error`, `directory_iterator`, `recursive_directory_iterator`, and `path` query/compare/lexical operations at `GLIBCXX_3.4.26`.
- Locale and facets: large const and constructor/destructor groups cover `moneypunct`, `numpunct`, `time_get`, `time_put`, `messages`, `collate`, `ctype`, `codecvt`, `money_get`, `money_put`, and internal locale caches/facet implementations for `char` and `wchar_t`.
- I/O and streams: the chunk includes `std::strstreambuf`, `basic_filebuf`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, wide `basic_istream` and `basic_ostream`, stream sentries, extraction/insertion overloads, `rdbuf`, `open`, `close`, `sync`, `seek`, `tell`, `getline`, `ignore`, and move/swap APIs.
- Concurrency and error APIs visible near the later part of the chunk include pieces of `std::system_error`, `std::__future_base`, `std::condition_variable`, `std::mutex`/`timed_mutex`-related APIs, and `std::thread` start/join/detach/hardware-concurrency symbols.
- C++11 ABI namespace: the last section enters `std::__cxx11` locale/string territory, including `std::__cxx11::moneypunct<char, ...>` and `std::__cxx11::moneypunct<wchar_t, ...>` initialization and constructor symbols.

## Versioning and ABI State

- The chunk contains exactly 3,455 `FUNC` entries.
- Dominant version tags in this range are `GLIBCXX_3.4` with 1,584 entries, `GLIBCXX_3.4.21` with 700 entries, `GLIBCXX_3.4.26` with 356 entries, and `GLIBCXX_LDBL_3.4` with 184 entries.
- Newer version tags visible in this chunk include `GLIBCXX_3.4.35` for module initializers, debug const attach/swap variants, and `basic_string::ends_with`; `GLIBCXX_3.4.34`; `GLIBCXX_3.4.33`; `GLIBCXX_3.4.32`; and `CXXABI_1.3.17`.
- `CXXABI_*` tags identify runtime ABI symbols supplied with libstdc++/libsupc++ compatibility, while `GLIBCXX_*` tags identify libstdc++ library ABI levels.  `GLIBCXX_LDBL_*` marks PowerPC long-double related variants and is particularly relevant for this target baseline.
- Default symbol versions are encoded with `@@`.  Compatibility symbols using single `@` occur for older spellings such as selected `basic_string` internals, stream `ignore`, `char_traits::eq`, `condition_variable::wait`, and `istreambuf_iterator::operator++`.  These single-`@` lines are important because they are intentionally not the default binding but remain part of the ABI contract.

## Control Flow and Generation Semantics

There is no runtime control flow inside the file.  Its control role is external:

- During libstdc++ ABI checks, the build/test machinery extracts exported symbols from the target library, normalizes them into baseline-record format, and compares the result to this file.
- Each line acts as an expected exported function symbol.  Missing lines indicate ABI removals or target/configuration mismatches; unexpected extra lines indicate newly exported ABI or ordering/filtering differences.
- Ordering matters for review and reproducibility.  The chunk is sorted by mangled name rather than by demangled API category, which is why related demangled APIs can be separated and why the line 3455 boundary cuts through a class-family group.
- The ABI checker interprets `FUNC:` as function-symbol class and the trailing version annotation as part of the expected exported symbol identity.  Changing either the mangled name or the version tag changes the ABI baseline.

## State and Data Model

- The only persistent state represented here is the target's expected dynamic function-symbol inventory.
- Each record has three logical fields: symbol kind (`FUNC`), mangled symbol name, and version binding (`@VERSION` or `@@VERSION`).
- C++ ABI state is encoded structurally in the mangled names: namespace, class template arguments, const/ref qualifiers, constructors/destructors, overload parameter types, transaction clone prefixes, and implementation-private helper names.
- Target state is encoded by this path: `powerpc64-linux-gnu/32` means this baseline is for the 32-bit multilib variant under a PowerPC64 GNU/Linux target, not the generic libstdc++ ABI and not necessarily the 64-bit PowerPC64 baseline.
- Historical ABI state is preserved by coexisting old and new forms, for example classic `std::basic_string`/`std::string` symbols beside `std::__cxx11::*` symbols, and default `@@` bindings beside compatibility `@` bindings.

## Dependencies

- ELF symbol versioning is a hard dependency: consumers must preserve the distinction between `@` and `@@` and must not strip version suffixes during comparison.
- It depends on GCC/libstdc++ mangling conventions, including Itanium C++ ABI mangling, GNU transaction clone prefixes, constructor/destructor encodings (`C1`, `C2`, `D0`, `D1`, `D2`), and template substitution spellings.
- It depends on libstdc++ ABI version maps that assign exported functions to `GLIBCXX_*`, `GLIBCXX_LDBL_*`, and `CXXABI_*` nodes.
- It depends on target configuration choices: PowerPC 32-bit ABI, GNU/Linux libc interfaces such as `_IO_FILE` and `__locale_struct`, wchar_t size/ABI, long-double ABI handling, threading support, filesystem support, and configured symbol visibility.
- Tooling dependencies are external to this chunk: symbol extraction, demangling, sorting, baseline comparison, and testsuite reporting live elsewhere in the libstdc++ build/test infrastructure.

## Risks and Fragile Points

- Editing this file by hand is high risk.  The entries are not declarations; they are ABI observations.  Removing, reordering, or retagging a symbol can hide an ABI regression or create false ABI-check failures.
- The line range includes implementation-private names such as `_M_*`, `_Rep`, debug-mode bases, locale caches, and `__cxxabiv1` internals.  Even though these are private-looking, they are exported and therefore part of the ABI contract.
- Single-`@` compatibility entries are easy to mishandle with simple parsers that split only on `@@`.  They must remain distinct from default-version entries.
- Demangling can collapse distinct ABI names into visually similar declarations, especially constructors/destructors, old/new string ABI variants, transaction clones, and overloads differing only by allocator/string namespace or integral width.  The mangled spelling is the authoritative identity.
- The file is target-specific.  Copying symbol expectations between `powerpc64-linux-gnu/32`, other PowerPC multilibs, or non-PowerPC targets can produce incorrect long-double, wchar_t, filesystem, and threading ABI expectations.
- The chunk boundary at line 3455 splits a coherent symbol family.  A reader looking only at this chunk will see `std::__cxx11::moneypunct<wchar_t, true>` initialization and constructors but not its destructors, which begin at line 3456.
- New C++ standard library features appear under older library namespaces and newer symbol versions.  For example, `basic_string::ends_with` appears in both classic and `std::__cxx11` string families with `GLIBCXX_3.4.35`; treating version tags as a simple C++ standard proxy would be misleading.

## Unresolved Cross-Chunk References

- Lines 3456-3458 continue the immediately preceding `std::__cxx11::moneypunct<wchar_t, true>` group with destructor variants.  This report's range stops before those entries.
- Lines 3459 onward begin `std::__cxx11::basic_string<char, ...>` non-const/internal symbols such as `_M_destroy`, `_M_dispose`, `_M_replace`, and `_S_compare`; those are outside this chunk but are direct continuations of the C++11 string ABI families already visible here.
- Object data symbols, vtables, typeinfo objects, exception globals, and any non-`FUNC` records are not visible in this chunk.  Later chunks of the same file are required to document them if present.
- The actual version-script definitions, symbol extraction rules, and ABI comparison code are not in this file.  They must be researched in libstdc++ build/test infrastructure chunks to explain how this baseline is produced and consumed.
- Source implementations for the listed APIs are spread across libstdc++ and libsupc++ sources.  This chunk identifies exported ABI surface only; it does not show function bodies, inline/out-of-line selection logic, or conditional compilation that caused each symbol to be emitted.
