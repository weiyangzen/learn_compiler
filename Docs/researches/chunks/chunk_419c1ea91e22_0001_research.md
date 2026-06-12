# Chunk Research: chunk_419c1ea91e22_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/x32/baseline_symbols.txt`
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the x86_64 GNU/Linux x32 libstdc++ ABI baseline symbol list. It is data, not executable source: every visible line is a `FUNC:` record containing one exported mangled C++ symbol and its symbol-version binding.

The baseline file has 6,162 total lines, so this chunk covers the first half of the function-symbol contract. It begins with C++20 module initializer symbols for `std` and `std.compat`, proceeds through CXXABI and libstdc++ function exports, and ends in the middle of the `std::__cxx11::basic_string<wchar_t>` member-function export group.

## APIs And Symbol Families

- Symbol record format: `FUNC:<mangled-name>@@<default-version>` for default exported definitions, with some compatibility aliases using single-`@` non-default version syntax.
- All 3,513 records in this chunk are function exports. No `OBJECT`, TLS, typeinfo object, vtable object, or size metadata lines appear in this range.
- Version namespaces visible here include `GLIBCXX_3.4` through `GLIBCXX_3.4.35` and `CXXABI_1.3` through `CXXABI_1.3.17`.
- The largest version cohorts in this chunk are `GLIBCXX_3.4` with 1,610 entries, `GLIBCXX_3.4.21` with 919 entries, `GLIBCXX_3.4.26` with 368 entries, `GLIBCXX_3.4.22` with 69 entries, and `GLIBCXX_3.4.35` with 53 entries.
- CXXABI exports cover typeinfo implementation classes and exception runtime helpers, including `__cxxabiv1::__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer/typeinfo catch and upcast helpers, exception-pointer APIs, and `bad_array_new_length`/related `what()` methods.
- libstdc++ exports include exception classes, debug-mode safe iterators, GNU extension internals, allocator and string APIs, iostreams, locale facets, filesystem, chrono timezone database hooks, random-device internals, system-error categories, and legacy strstream support.
- Both old ABI string symbols such as `std::basic_string`/`std::string` aliases and new ABI `std::__cxx11::*` symbols are present. This chunk contains many `char` and `wchar_t` overload sets.

## Control Flow

There is no direct control flow in this text file. Its operational role is in ABI validation:

- libstdc++ ABI-checking tools compare the symbols emitted by a built `libstdc++.so`/`libsupc++.so` for the x32 target against this baseline.
- Each line acts as a required function-level export contract. A missing line indicates a possible removed or hidden ABI symbol; an unexpected new line can indicate an ABI addition that needs version-map and baseline review.
- The order is lexical/by generated baseline output, not runtime dispatch order. Control flow between functions is not represented here.
- Runtime behavior is only inferable from symbol names. For example, exported `time_get`, `money_get`, `num_put`, filesystem, streambuf, and string members correspond to library code elsewhere, but this file does not encode their implementations.

## State And Data Effects

- The file records exported ABI state for one target variant: `x86_64-linux-gnu/x32`, where pointer-sized parameters in mangled names commonly appear as unsigned `j`/32-bit-sized ABI spellings rather than the LP64 forms used by the non-x32 baseline.
- It does not mutate runtime state. Its effect is build/test metadata: changing a line changes what the ABI checker accepts for this target.
- Symbol-version state is central. The same logical API can appear under old and newer version nodes, and some records intentionally preserve compatibility aliases, such as old `GLIBCXX_3.4` entries beside later default `GLIBCXX_3.4.5` or `GLIBCXX_3.4.21` variants.
- The chunk includes newly versioned `GLIBCXX_3.4.35` exports for module initializers, debug safe-iterator const overloads, string `starts_with`/`ends_with`, default-construction-constrained string constructors, and related recent ABI additions.
- Because this is a baseline, deletion, demotion from `@@` to `@`, spelling changes in mangled names, or movement to a different version node are externally visible ABI changes.

## Dependencies

- The content depends on the libstdc++ symbol version scripts, target configuration, compiler ABI mangling, enabled library features, and the generated export set from the x32 build.
- It corresponds to symbols implemented across libstdc++ and libsupc++ sources, including exception handling, RTTI, debug mode, locale, filesystem, chrono, iostream, string, allocator, and GNU extension implementation files.
- The CXXABI entries depend on the Itanium C++ ABI naming and libsupc++ runtime contracts.
- ABI-check generation depends on tooling outside this chunk, typically `nm`/`readelf`-style symbol extraction plus libstdc++ scripts that normalize emitted symbols into `baseline_symbols.txt`.
- The chunk is target-specific. It should not be assumed interchangeable with x86_64 LP64, i386, or other architecture baselines.

## Notable Symbol Groups

- Lines 1-2: C++ module initializer exports for `std` and `std.compat`, versioned at `GLIBCXX_3.4.35`.
- Lines 3-71: transaction-safe clone exports for standard exception constructors, destructors, and `what()` functions, mostly versioned at `GLIBCXX_3.4.22` with CXXABI exception entries.
- Lines 72-101 and 182-198: core `__cxxabiv1` RTTI class destructors and catch/upcast/dynamic-cast helpers.
- Lines 107-214: debug-mode iterator and safe-container support, including new const-qualified `GLIBCXX_3.4.35` safe-sequence operations.
- Lines 215-367: old-ABI `std::basic_string<char/wchar_t>` const access/search/comparison APIs, including `starts_with` and `ends_with` additions at `GLIBCXX_3.4.35`.
- Lines 370-426 and around 1974-2019: `std::filesystem` and `std::filesystem::__cxx11` path, directory iterator, error, and operation exports at `GLIBCXX_3.4.26`.
- Lines 428-1320: locale and facet APIs, including `moneypunct`, `numpunct`, `messages`, `time_get`, `money_get`, `money_put`, `codecvt`, `collate`, `num_get`, and `num_put`, with both old and `std::__cxx11` ABI forms.
- Lines 1366-1947: old-ABI `std::basic_string<wchar_t>` and `std::string` mutation, construction, replacement, reserve, and concatenation exports.
- Lines 2020-3075: stream and file-buffer exports, including `basic_filebuf`, `basic_fstream`, `basic_ios`, `basic_iostream`, `basic_istream`, `basic_ostream`, `basic_streambuf`, `basic_stringbuf`, string streams, and legacy strstreams.
- Lines 3117-3513: new-ABI `std::__cxx11` locale and `basic_string` exports; the chunk ends while still inside the `std::__cxx11::basic_string<wchar_t>` overload set.

## Risks And Invariants

- Baseline churn is high risk. A changed mangled spelling can represent a true ABI break, a target ABI mismatch, or an accidental generation/configuration difference.
- The `@@` default-version marker is semantically important. Replacing it with single `@`, or vice versa, changes default symbol binding expectations.
- Compatibility aliases are intentional. Duplicate-looking APIs with different version nodes should not be deduplicated without checking the version map and ABI history.
- The x32 ABI uses target-specific type sizes in mangled names. Regenerating this file with an LP64 compiler or wrong multilib would produce systematically different symbols.
- The file is sorted/generated data. Manual edits can mask ABI regressions or create false-positive ABI failures in later checks.
- Newer groups such as `GLIBCXX_3.4.35` must stay consistent with the corresponding version script entries and with neighboring architecture baselines that intentionally support the same exports.

## Unresolved Cross-Chunk References

- The chunk ends at line 3513 in the middle of the `std::__cxx11::basic_string<wchar_t>` `replace` overload group. Lines after this chunk continue with additional `replace`, `reserve`, `_M_*`, construction, assignment, and other new-ABI string exports.
- Object exports, vtables, typeinfo objects, and any later function families in the full baseline are outside this range.
- The version script definitions that assign these symbols to `GLIBCXX_*` and `CXXABI_*` nodes are outside this file.
- Implementations of all referenced functions are outside the chunk; this report only infers API families from mangled/demangled symbol names.
- The generation command and comparison harness for updating or validating this baseline are not visible in this range.
