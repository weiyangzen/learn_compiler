# Chunk Research: chunk_bd4f9f51559e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/x86_64-linux-gnu/x32/baseline_symbols.txt`
Line range: 3514-6162

## Overview

This chunk is the final 2,649-line segment of the x86_64-linux-gnu x32 libstdc++ ABI baseline symbol list. It is not executable implementation code; it is a generated ABI contract inventory. Each row records an exported dynamic symbol, its kind (`FUNC`, `OBJECT`, or `TLS`), an object size when applicable, the mangled symbol name, and the symbol version node after `@@`.

The chunk contains 1,133 function exports, 1,514 object exports, and 2 thread-local storage exports. The dominant versions are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with additional ABI additions through `GLIBCXX_3.4.35` and C++ ABI versions through `CXXABI_1.3.15`, plus `CXXABI_FLOAT128`.

## APIs And Symbol Families

- `std::__cxx11::basic_string<wchar_t>`: the chunk opens in the middle of the wide-string C++11 ABI family. It includes `replace`, `reserve`, `pop_back`, `_M_append`, `_M_assign`, `_M_create`, `_M_length`, `_M_mutate`, `_S_assign`, `push_back`, constructors, destructors, assignment operators, `operator[]`, and `operator+=`. Most entries are `GLIBCXX_3.4.21`, with later default-construction symbols at `GLIBCXX_3.4.35` and `string_view` wrapper constructors at `GLIBCXX_3.4.26`.
- C++11 locale facets: constructors, destructors, facet ids, guard variables, typeinfo, and vtables for `std::__cxx11::collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, `money_put`, and their `*_byname` variants for `char` and `wchar_t`.
- C++11 string stream family: exported operations for `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`, including `str`, `swap`, `setbuf`, `seekoff`, `seekpos`, `overflow`, `pbackfail`, `underflow`, move constructors, allocator-aware constructors, destructors, and move assignment. Newer rvalue/allocator overloads appear at `GLIBCXX_3.4.29`; default constructors appear at `GLIBCXX_3.4.26`.
- Classic `std` locale and stream APIs: `std::codecvt`, `collate`, `num_get`, `num_put`, `time_get`, `time_put`, `money_get`, `money_put`, `moneypunct`, `messages`, `numpunct`, `locale`, `ctype`, `ios_base`, `basic_streambuf`, file/string/iostream vtables, and legacy `strstream` symbols.
- C++17/C++20/C++23 support exports: `std::from_chars`/`to_chars` for `_Float128`, float16, and bfloat16 helper symbols; `std::__format` formatting/encoding helpers; `std::__detail` atomic wait/notify helper exports; `std::__syncbuf_get_mutex`; and `std::ios_base_library_init`.
- C++ ABI/runtime exports: aligned `operator new`/`delete`, exception handling helpers such as `__cxa_call_terminate` and `__cxa_init_primary_exception`, RTTI/typeinfo records for fundamental, decimal, char8/16/32, floatN, bfloat16, `__float128`, pointer, and const-pointer types, plus CXXABI version-node marker objects.
- Static ABI objects: many `OBJECT` records are facet ids, guard variables, vtables, VTTs, typeinfo objects, typeinfo names, numeric limits constants, `ios_base` flags, locale category constants, error/future category objects, and version-node marker objects.
- TLS exports: the chunk ends with `std::__once_call` and `std::__once_callable` at `GLIBCXX_3.4.11`, the thread-local state used by `std::call_once` machinery.

## Control Flow

There is no source-level control flow in this file. The meaningful flow is the ordered ABI inventory:

1. Continues the `std::__cxx11::basic_string<wchar_t>` symbol family from the previous chunk.
2. Moves through C++11 locale facets and C++11 string buffer/string stream exports.
3. Lists classic locale, stream, `ios_base`, codecvt, numeric conversion, format, atomic wait, and runtime helper functions.
4. Switches into ABI metadata objects: version-node markers, typeinfo, typeinfo names, vtables, VTTs, facet ids, guard variables, numeric constants, and locale/ios static objects.
5. Ends at the final two TLS symbols for `std::call_once`.

At runtime, the `FUNC` entries imply behavior in the corresponding libstdc++ implementation objects, but this baseline file only checks that those symbols remain exported with the expected names and versions.

## State

The externally visible state in this chunk is ABI state rather than mutable program state in this text file:

- `OBJECT:0` entries model version-node marker exports such as `GLIBCXX_3.4.30` through `GLIBCXX_3.4.35` and `CXXABI_1.3.10` through later CXXABI nodes.
- Facet id objects and their guard variables preserve locale facet singleton identity and initialization ABI.
- Vtables, VTTs, RTTI objects, and typeinfo names preserve class layout, virtual dispatch, and RTTI ABI for stream, locale, exception, future, thread, PMR, and CXXABI-related types.
- Numeric limits and `ios_base` constants expose fixed object sizes and symbol names that downstream binaries may reference directly.
- TLS symbols expose per-thread storage hooks for once-call support.

Observed object-size distribution is broad: many constants are 1, 4, 8, 12, or 16 bytes; larger RTTI/vtable/typeinfo-name objects include sizes such as 52, 60, 64, 77, 140, 144, 148, and two 1028-byte entries.

## Dependencies

This chunk depends on libstdc++'s ABI generation and comparison machinery interpreting the line format exactly. Downstream consumers include ABI tests, symbol-diff tooling, package QA, and compatibility checks for the x32 multilib target.

Symbol families visible here depend on these implementation areas:

- `std::__cxx11` string and stringstream implementation headers/sources.
- Locale facet implementation, C locale glue, and facet cache objects.
- Iostream, streambuf, fstream, stringstream, and legacy strstream implementation.
- Codecvt and character conversion support, including char8/16/32, floatN, bfloat16, and `__float128` ABI support.
- C++ ABI runtime support for RTTI, exception handling, allocation/deallocation, and fundamental typeinfo.
- Thread/once-call support for TLS entries.
- Symbol version scripts that assign `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_FLOAT128` versions.

## Risks

- ABI drift risk is high: changing any mangled name, size field, symbol kind, or version tag can break baseline comparisons and may signal an incompatible libstdc++ ABI change.
- The chunk mixes old and new ABI namespaces (`std::` and `std::__cxx11`). Incorrectly moving a symbol between them would affect binaries compiled with different string/list ABI settings.
- The x32 ABI uses 32-bit-sized parameters in many mangled signatures where LP64 builds may differ. Reusing this baseline for non-x32 targets would produce false failures.
- Object-size entries are architecture-sensitive. Vtables, RTTI records, guard variables, and constants must remain consistent with the x32 data model.
- Newer versioned exports such as `GLIBCXX_3.4.31` through `GLIBCXX_3.4.35` and `CXXABI_1.3.14`/`1.3.15` are easy to misclassify as accidental additions unless compared against the matching GCC/libstdc++ release expectations.
- Because this is a generated text baseline, hand-editing individual lines without regenerating from the target library can mask a real implementation or version-script problem.

## Unresolved Cross-Chunk References

- The line range begins mid-family: lines immediately before 3514 also contain `std::__cxx11::basic_string<wchar_t>::replace` overloads. Any merged report should treat the wide-string C++11 `basic_string` API as spanning the previous chunk boundary.
- This chunk is the end of the source file (`wc -l` reports 6162 lines), so there is no following chunk after the TLS entries.
- Many objects here are metadata companions for functions and classes that may have primary implementations listed in earlier chunks, especially vtables/typeinfo for stream, locale, exception, and CXXABI classes.
- Version-node marker objects in this chunk summarize symbol versions used across the whole file, not only this line range; their full meaning depends on all previous chunks.
- `std::__format`, atomic wait/notify helpers, float conversion helpers, and `ios_base_library_init` appear as small clusters here, but related templates, inline users, or caller-facing overloads may be represented elsewhere in the baseline or in source files outside this ABI inventory.
