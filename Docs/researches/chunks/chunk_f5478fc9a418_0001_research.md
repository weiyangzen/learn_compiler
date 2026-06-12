# Chunk Research: chunk_f5478fc9a418_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-solaris/baseline_symbols.txt`
Line range: 1-3507

## Scope

This chunk is the first 3,507 lines of an i386 Solaris libstdc++ ABI baseline file. It is a static symbol inventory, not executable C++ source. Every visible line has the form:

`FUNC:<mangled-symbol>@@<symbol-version>`

The chunk therefore defines exported function-symbol expectations for ABI compatibility checks on this target. It includes no local declarations, loops, branches, data definitions, or runtime bodies. Its control-flow significance comes from how libstdc++ ABI tooling consumes the file: generated or current shared-library symbols are compared against this baseline, and mismatches indicate added, removed, or wrongly versioned exports.

## API Surface

All 3,507 entries in this range are `FUNC` records. No `OBJECT`, `TLS`, weak-object, size, architecture note, or comment records appear in the chunk.

Visible symbol-version families:

- `GLIBCXX_3.4`: 1,579 entries.
- `GLIBCXX_3.4.21`: 947 entries.
- `GLIBCXX_3.4.26`: 369 entries.
- `GLIBCXX_3.4.35`: 53 entries.
- Other `GLIBCXX_3.4.*` versions from `.1` through `.34` appear in smaller groups.
- `CXXABI_1.3` and later `CXXABI_1.3.*` versions appear for C++ ABI, RTTI, exception, and exception-pointer APIs.

Major API groups visible in the chunk:

- Module-related initialization exports at lines 1-2: `initializer for module std` and `initializer for module std.compat`, both versioned `GLIBCXX_3.4.35`.
- Transactional-memory clone exports at lines 3-71 for exception constructors, destructors, and `what()` members. These include `std::exception`, `std::bad_exception`, `std::logic_error`, `std::runtime_error`, and derived standard exception classes, split across `CXXABI_1.3.10` and `GLIBCXX_3.4.22`.
- `__cxxabiv1` RTTI/type-info support at lines 72 onward, including destructors and virtual helper methods for `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer type info, function type info, array type info, enum type info, and pointer-to-member type info.
- `__gnu_debug` safe iterator and safe sequence support, including attach, detach, swap, singularity, comparison, unordered-container, and error-formatting helpers.
- `__gnu_cxx` support APIs, including atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf` specializations for `char` and `wchar_t`, verbose terminate handling, free-list helpers, and parallel settings accessors.
- Legacy copy-on-write `std::basic_string`/`std::string`/`std::wstring` APIs, including const accessors, find/compare/substr operations, allocator access, capacity queries, old `_Rep` internals, and newer compatibility additions such as `starts_with`, `ends_with`, and `basic_string_view` conversion exports.
- `std::filesystem` APIs in both non-`__cxx11` and `__cxx11` path/error forms, including path decomposition, directory iterators, recursive-directory iterator state, status/query functions, permissions, copy/rename/remove-like operations, current/temp directory APIs, symlink/hard-link APIs, and `filesystem_error` constructors/destructors/accessors.
- Locale, facet, and formatting APIs, including `moneypunct`, `__timepunct`, `time_get`, `money_get`, codecvt UTF-8/UTF-16/UTF-8-UTF-16 base classes, num/locale support, and `std::__cxx11` locale facet variants.
- I/O and stream APIs, including `basic_filebuf`, `basic_fstream`, `basic_ifstream`, `basic_ofstream`, `basic_iostream`, `basic_istream`, `basic_ostream`, `basic_streambuf`, `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` constructors, destructors, open/close/is_open/rdbuf/str/swap/move-assignment exports.
- Error and exception classes including `std::logic_error`, `std::runtime_error`, `std::bad_weak_ptr`, `std::future_error`, `std::bad_function_call`, `std::bad_typeid`, `std::lock_error`, `std::bad_array_length`, and `std::bad_array_new_length`.
- `std::pmr` memory-resource exports around lines 3074-3080: `memory_resource` destructors and default resource accessors/mutators.
- `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` APIs. The chunk contains const accessors and operations earlier in the range and mutable/constructor groups near the end. Lines 3230-3507 cover part of the mutable/new-ABI string implementation, ending in the middle of the `std::__cxx11::basic_string<wchar_t>` constructor set.

Approximate demangled grouping from sampled and counted entries:

- `std iostreams/streambufs`: about 682 entries.
- Legacy `std::basic_string` family: about 488 entries.
- `std::__cxx11::basic_string`: about 416 entries visible in this chunk.
- `std::filesystem`: about 258 entries.
- `std::__cxx11` locale facets: about 222 entries.
- Standard exceptions/errors: about 157 entries.
- Transaction clones: 69 entries.
- `__gnu_cxx`: 54 entries.
- `__cxxabiv1` RTTI/ABI: 47 entries.
- `__gnu_debug`: 35 entries.
- `std::pmr`: 26 entries.
- Module initializers: 2 entries.

## Control Flow

There is no source-level control flow in this chunk. The file is consumed declaratively by ABI validation tooling.

The effective processing flow is:

1. Read each line as a baseline symbol record.
2. Interpret `FUNC` as the exported symbol kind.
3. Use the mangled name as the link-visible identity.
4. Use the `@@` suffix as the required default symbol version.
5. Compare the current built libstdc++/libsupc++ symbol table for the i386 Solaris target against these records.

Ordering appears grouped lexicographically by mangled name and by ABI namespace patterns rather than by runtime ownership. That ordering is itself important for generated-baseline diffs: broad moves or re-sorts would create noisy changes even if the ABI set were unchanged.

## State

The chunk encodes ABI state, not mutable program state.

Important state represented by the records:

- Export presence: each line asserts that an exported function symbol must be present for this target.
- Symbol kind: all visible entries are functions.
- Default symbol version: the `@@GLIBCXX_*` or `@@CXXABI_*` suffix is part of the ABI contract.
- Dual ABI state: both legacy string/locale/filesystem forms and `std::__cxx11` forms appear. This is central to libstdc++'s old/new ABI coexistence.
- Target state: this file is under `config/abi/post/i386-solaris`, so the symbol set is platform-specific and should not be generalized blindly to other Solaris architectures or non-Solaris targets.

The most sensitive state in this chunk is version assignment. For example, the same high-level library area can contain old `GLIBCXX_3.4` exports, C++11-era `GLIBCXX_3.4.21` exports, filesystem `GLIBCXX_3.4.26` exports, and newer additions such as `GLIBCXX_3.4.35`.

## Dependencies

Direct semantic dependencies visible from symbol names:

- Itanium C++ ABI and libsupc++ exception/RTTI machinery through `CXXABI_*` symbols and `__cxxabiv1`.
- libstdc++ public and implementation namespaces: `std`, `std::__cxx11`, `std::_V2`, `std::filesystem`, `std::pmr`, `__gnu_cxx`, `__gnu_debug`, and `__gnu_parallel`.
- C and POSIX/Solaris runtime interfaces implied by demangled signatures, including `FILE`/`__FILE`, `tm`, file handles, filesystem paths, directory iteration, symlinks, hard links, permissions, timestamps, and low-level file status/error-code plumbing.
- Character and locale infrastructure: `char`, `wchar_t`, `char16_t`, `char32_t`, `__mbstate_t`, locale facets, `codecvt`, `time_get`, `money_get`, and monetary/time punctuation tables.
- Threading/concurrency-related library state through atomics, pool allocator mutex/free-list helpers, `std::condition_variable_any`, shared pointer lock policy symbols, and debug safe-iterator mutex accessors.
- ABI version scripts and symbol-generation machinery outside this file. The chunk only records the post-build expected exports; it does not define how those exports are implemented or selected.

## Risks

- ABI break risk: deleting, renaming, changing kind, or changing version on any line can break existing binaries on i386 Solaris.
- Version drift risk: changing `@@GLIBCXX_*` or `@@CXXABI_*` suffixes is not a cosmetic edit. It changes which version node provides the default symbol.
- Dual-ABI risk: old string exports and `std::__cxx11` exports coexist in the same range. Accidentally collapsing them can break applications built with either ABI mode.
- Platform risk: this baseline is target-specific. Applying findings or changes from this file to other `config/abi/post/*` baselines without comparing target differences can create false ABI failures.
- Generated-file risk: manual edits may be overwritten by ABI baseline regeneration or may mask a real build/export problem.
- Chunk-boundary risk: line 3507 ends inside the `std::__cxx11::basic_string<wchar_t>` constructor exports. Any conclusion about that class's complete exported surface requires the next chunk.
- Internal-symbol risk: many entries are implementation details with public ABI consequences, such as `_M_*`, `_S_*`, `_Rep`, debug iterator internals, and codecvt base internals. They are not safe to treat as private from the ABI baseline's perspective.
- Demangling ambiguity risk: research summaries rely on Itanium demangling. The authoritative data remains the exact mangled spelling and version suffix in this file.

## Unresolved Cross-Chunk References

- The `std::__cxx11::basic_string<wchar_t>` constructor group starts before the chunk boundary and continues after line 3507. The next chunk is needed to see the remaining constructors, destructor/assignment entries, and any subsequent new-ABI string groups.
- This chunk starts at the beginning of the file, so there is no prior chunk dependency for earlier context.
- The full per-file ABI picture requires later chunks for non-function records if any exist after line 3507, remaining string exports, additional locale/algorithm/container exports, object/vtable/typeinfo records, and any symbols beyond the first 3,507 function entries.
- Because this is an ABI baseline, implementation references are external to this file. Source definitions for the listed symbols live throughout libstdc++/libsupc++ sources and are not visible in this chunk.
