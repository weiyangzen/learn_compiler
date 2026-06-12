# Chunk Research: chunk_2320ba373dbb_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i486-linux-gnu/baseline_symbols.txt`
Line range: 1-3513

## Scope And Format

This chunk is the first 3,513 lines of an i486 GNU/Linux libstdc++ ABI baseline symbol file. It is data, not executable source. Every line in this range is a `FUNC:` record naming one exported function symbol and its symbol-version binding. The chunk contains no `OBJECT:`, `TLS:`, or `NOTYPE:` records; object data begins later in the full file.

Each entry follows the generated baseline shape:

`FUNC:<mangled-or-special-symbol><version-binding><version-node>`

Most bindings use the default-version marker `@@`; 3,486 entries in this range are default-versioned. The range also contains 27 compatibility/non-default entries with a single `@`, for example old `std::basic_string<wchar_t>` internals that retain historical `GLIBCXX_3.4` aliases alongside newer default versions.

## APIs And ABI Surface

The visible exported APIs are the function half of the i486 libstdc++/libsupc++ dynamic ABI. Important symbol families in this chunk include:

- C++20 module initializer exports for `std` and `std.compat` at `GLIBCXX_3.4.35` on lines 1-2.
- Transactional-memory clone symbols for standard exception constructors, destructors, and `what()` implementations on lines 3-70. These use `_ZGTt...` names and bind mostly to `GLIBCXX_3.4.22`, with `std::exception`/`std::bad_exception` clones bound under `CXXABI_1.3.10`.
- `__cxxabiv1` RTTI/type-info virtual functions and destructors on lines 71-101 and 182-198, including `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, pointer and function type-info operations, and dynamic-cast/upcast helpers.
- `__gnu_debug` safe iterator, safe sequence, safe unordered-container, and debug error formatter functions on lines 111-125 and 199-214, including new const overloads/versioned additions at `GLIBCXX_3.4.35`.
- `__gnu_cxx` implementation helpers on lines 128-181, including atomic add/exchange helpers, pool allocator internals, `stdio_sync_filebuf<char/wchar_t>` operations, verbose terminate handling, and pool/free-list functions.
- Old ABI `std::basic_string<wchar_t>` (`_ZNSbIw...` and `_ZNKSbIw...`) symbols, including copy-on-write representation internals, string search/compare/accessors, C++11-era additions, and C++20 `starts_with`/`ends_with` entries.
- Locale, facet, formatting, parsing, and I/O exports across `std::locale`, `std::codecvt`, `std::collate`, `std::messages`, `std::money_get`, `std::money_put`, `std::moneypunct`, `std::num_get`, `std::num_put`, `std::numpunct`, `std::time_get`, and `std::time_put`.
- Standard stream and buffer APIs for narrow and wide characters, including `basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, `basic_filebuf`, `basic_streambuf`, `basic_ifstream`, `basic_ofstream`, and related swaps, constructors, destructors, open/close, seek, overflow/underflow, and state operations.
- Filesystem and path exports under `std::filesystem::__cxx11`, plus `std::filesystem::filesystem_error`, versioned mainly around `GLIBCXX_3.4.26` and later additions.
- Exception and error-category APIs including `std::logic_error`, `std::runtime_error`, `std::overflow_error`, `std::system_error`, `std::bad_alloc`, `std::bad_cast`, `std::ios_base::failure`, `std::__exception_ptr::exception_ptr`, and list-node internals.
- New ABI `std::__cxx11::basic_string<char>` and partial `std::__cxx11::basic_string<wchar_t>` exports. The range includes constructors, destructors, assignment, iterator access, mutation, append/insert/replace, capacity, internal allocation helpers, `string_view` wrappers, and newer default-constructor constraint symbols at `GLIBCXX_3.4.35`.

Symbol-version nodes visible in this chunk span `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`. The heaviest concentrations are `GLIBCXX_3.4` legacy exports, `GLIBCXX_3.4.21` new-ABI/C++11 string and stream additions, `GLIBCXX_3.4.26` filesystem/string-view related additions, and `GLIBCXX_3.4.35` recent module/debug/string start/end symbols.

## Control Flow And Consumption

There is no in-file runtime control flow. Operationally, this file participates in libstdc++ ABI validation:

1. The libstdc++ build/test machinery extracts exported symbols from the just-built shared library for the `i486-linux-gnu` target.
2. The extracted symbol list is normalized into records such as `FUNC:` and compared against this baseline.
3. Missing lines indicate ABI removals or symbol-version regressions; unexpected extra lines can indicate new exports that need deliberate versioning and baseline updates.
4. The line order is significant as a stable sorted/generated representation, even though symbol lookup at runtime is performed by ELF dynamic linking and version nodes rather than this text file.

Within this chunk, logical grouping is mostly by mangled-symbol sort order, not by C++ header or implementation file. That means API families are contiguous only when their mangled names share prefixes; for example old-ABI string members are split between const and non-const mangled prefixes, and the chunk boundary cuts through the new wide-string family.

## State And Invariants

The primary state encoded here is ABI compatibility state:

- Symbol identity: the exact mangled function name, including ABI tags such as `B5cxx11`, namespace components such as `std::__cxx11`, template arguments, and overloaded signatures.
- Symbol kind: all records in this chunk are `FUNC`, so they represent callable exported functions or special callable entry points.
- Version binding: each symbol is tied to a `GLIBCXX_*` or `CXXABI_*` node. Changing a version node is an ABI change even if the demangled function name appears unchanged.
- Default versus compatibility binding: `@@` marks the default symbol version, while single `@` marks a non-default historical version retained for backwards compatibility.
- Target width and ABI assumptions: parameter encodings use i486-sized types; for example many string sizes appear as `j` (`unsigned int`) rather than 64-bit size encodings. This baseline should not be mixed with x86_64 or other architecture baselines.

The chunk also reflects dual ABI state in libstdc++: old ABI `std::basic_string` symbols using `Ss`/`Sb...` coexist with new ABI `std::__cxx11::basic_string` symbols introduced at `GLIBCXX_3.4.21` and later.

## Dependencies

This baseline depends on several layers outside the text file:

- GNU ld/ELF symbol versioning semantics for `@` and `@@`.
- The libstdc++ ABI checker/generation scripts that produce and compare `baseline_symbols.txt` files.
- GCC C++ mangling and demangling rules, including ABI tags, constructor/destructor variants (`C1`, `C2`, `D0`, `D1`, `D2`), ref-qualified names, and transactional-memory clone prefixes.
- libstdc++ implementation headers and sources that actually define these exports, especially exception handling, locales, iostreams, filesystem, debug mode, parallel mode, string, and allocator internals.
- libsupc++/CXXABI implementation for RTTI, exception pointer, type-info, and low-level exception symbols.
- Target configuration for `i486-linux-gnu`, including 32-bit size/alignment effects on mangled signatures and exported ABI.

## Risks

- Manual edits are high risk. A typo in a mangled name, missing underscore, or changed version node can cause false ABI checker failures or mask a real ABI break.
- Treating this as portable across architectures is unsafe. The path and mangled signatures are target-specific for i486 Linux.
- Demangled names alone are insufficient for review. Constructor/destructor variants, ABI tags, ref-qualification, and default/non-default version bindings must be preserved exactly.
- Symbols with old and new ABI string forms are easy to conflate. `std::basic_string` compatibility symbols and `std::__cxx11::basic_string` symbols represent different ABI contracts.
- The chunk includes historical aliases with single-`@` bindings. Removing or defaulting these would break binaries linked against older libstdc++ versions.
- New `GLIBCXX_3.4.35` additions in this chunk, including module initializers and debug/string helpers, should be checked against the intended current version script rather than inferred from nearby older symbols.
- The file is generated/sorted. Reordering may create noisy diffs or confuse comparison tooling even if the same symbols remain present.

## Unresolved Cross-Chunk References

- Lines 3514 and later continue the `std::__cxx11::basic_string<wchar_t>` export block that begins before the end of this chunk. The full wide-string constructor, replacement, reserve, assignment, and destructor surface must be completed by the next chunk before a per-file summary can describe it as a whole.
- This chunk contains only `FUNC:` records. The full file also contains later `OBJECT:` records for vtables, typeinfo, global stream objects, locale IDs, and similar exported data; those are needed to characterize the complete ABI baseline.
- Some API families visible here likely have non-function companion symbols later in the file, such as vtables/typeinfo for exceptions, facets, filesystem errors, and iostream classes.
- The chunk starts at the beginning of the file, so there is no preceding source content dependency, but it is still only a partial ABI view because the file has 6,102 total lines.
