# Chunk Research: chunk_9ab706fba7aa_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/baseline_symbols.txt`
Line range: 3508-6041

## Scope

This chunk is the final segment of the SPARC Solaris libstdc++ ABI baseline symbol list. It is declarative ABI data, not executable C++ source. Each line records an exported dynamic symbol with a kind prefix, optional object/TLS size, mangled symbol name, and symbol version such as `GLIBCXX_3.4.21` or `CXXABI_1.3.14`.

The range contains 2534 entries:

- `FUNC`: 1093 exported functions.
- `OBJECT`: 1439 exported data symbols, version nodes, RTTI records, vtables, VTTs, guard variables, and constants.
- `TLS`: 2 exported thread-local storage symbols.

## APIs And ABI Surface

The chunk starts at line 3508 inside the `std::__cxx11::basic_string<wchar_t>` exported member set. This continues the C++11 ABI namespace surface and includes constructors, assignment operators, element access, concatenation, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` exports for `char` and `wchar_t`.

Major function families visible in this chunk include:

- C++11 string and string stream APIs: `std::__cxx11::basic_string`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`.
- Locale facet APIs: `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, `money_put`, plus their `*_byname` forms in both legacy `std::` and C++11 `std::__cxx11` ABI namespaces.
- Locale access helpers: explicit `std::has_facet`, `std::use_facet`, and `std::__try_use_facet` instantiations.
- Character conversion APIs: `std::to_chars` for `float`, `double`, and `long double`, plus internal float16 and bfloat16 conversion helpers introduced under newer `GLIBCXX_3.4.31` tags.
- Formatting and wait/notify internals: `std::__format::__do_vformat_to`, locale encoding conversion helpers, `std::__detail::__wait_impl`, `__notify_impl`, and `__wait_until_impl`.
- Runtime and ABI support: `operator new`, `operator delete`, `__cxa_*` exception/guard/vector routines, `__dynamic_cast`, `__gxx_personality_v0`, atomic flag helpers, and `__once_proxy`.

Major object/data families include:

- Symbol version node markers, recorded as `OBJECT:0`, for `CXXABI_*` and `GLIBCXX_*` versions.
- `std::numeric_limits<T>` static data for fundamental types, including boolean flags and exponent/digit constants.
- Locale category constants and facet `id` objects, with matching 8-byte guard variables for lazy initialization.
- RTTI and typeinfo-name records for C++ ABI fundamental types, decimal and extended floating types, `char8_t`, `char16_t`, `char32_t`, `std::exception`, stream classes, locale facets, `std::pmr::memory_resource`, and future/thread support classes.
- Vtables and VTTs for stream buffers, string streams, iostreams, locale facets, moneypunct facets, strstream classes, and `__gnu_cxx` stdio file buffers.
- Prime-list tables for `std::__detail` and `std::tr1::__detail`, each exported as a 1028-byte object.

The two TLS exports at the end are:

- `std::__once_call@@GLIBCXX_3.4.11`
- `std::__once_callable@@GLIBCXX_3.4.11`

These are part of `std::call_once`/once-flag implementation state.

## Control Flow

There is no runtime control flow in this text file. The important ordering is file-format and ABI-check ordering:

- Lines 3508-4600 are `FUNC` entries.
- Lines 4601-6039 are `OBJECT` entries.
- Lines 6040-6041 are `TLS` entries.

Consumers of this baseline compare an actual shared library symbol dump against this ordered list. The effective "flow" is therefore parse-by-line, classify by prefix, compare mangled symbol identity, object size where present, and verify the attached symbol version.

The chunk begins mid-family: earlier lines likely contain the first part of the `std::__cxx11::basic_string<wchar_t>` API. It also ends at the physical end of the file, so the TLS entries close the complete baseline.

## State And Data

State represented here is ABI state rather than program state. The relevant state dimensions are:

- Symbol kind: `FUNC`, `OBJECT`, or `TLS`.
- Object/TLS size: `OBJECT:<size>` and `TLS:<size>` encode exported storage size; common sizes include 1-byte `numeric_limits` flags, 4-byte numeric constants and locale masks, 8-byte RTTI/guards/VTT records, 52/60/64-byte vtables, and 1028-byte prime lists.
- Symbol version: this chunk spans `CXXABI_1.3` through newer `CXXABI_1.3.15`, and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`.
- ABI namespace split: both old `std::basic_string`/stream/facet names and C++11 ABI `std::__cxx11::*` names are exported and versioned separately.
- Platform data-model assumptions: object sizes reflect the SPARC Solaris baseline being recorded; changes in pointer width, ABI flags, compiler configuration, or Solaris linker behavior can change these sizes and symbol sets.

Version distribution in this range is dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with newer additions visible at `GLIBCXX_3.4.26`, `.29`, `.31`, `.34`, and `.35`. The newest visible function additions include C++ formatting helpers, wait/notify internals, syncbuf support, and constrained/default-constructor variants for `std::__cxx11::basic_string<wchar_t>`.

## Dependencies

This baseline depends on GCC/libstdc++ ABI conventions and the Solaris/SPARC dynamic linker symbol format used by the libstdc++ ABI-checking machinery. The symbols reference these external domains:

- GNU libstdc++ exported namespace and version scheme: `GLIBCXX_*`.
- C++ ABI runtime namespace and version scheme: `CXXABI_*` and `CXXABI_TM_1`.
- Itanium-style C++ mangling as used by GCC on this target.
- Solaris/SPARC target configuration for symbol availability, object sizes, long-double/floating-type support, TLS layout, and locale/iostream instantiations.
- libstdc++ components for strings, streams, locales, numerics, atomics, futures, threads, memory resources, formatting, character conversion, and exception handling.

## Risks

- Because this is a baseline file, accidental edits are ABI-significant. Adding, deleting, reordering, or changing a symbol version can cause ABI comparison tests to fail or mask a real ABI break.
- The chunk starts mid-class family. Reviewing this chunk alone cannot confirm whether all `std::__cxx11::basic_string<wchar_t>` overloads are present; earlier chunk context is needed.
- Demangling is lossy for exact baseline maintenance. The mangled names in the file are authoritative; demangled descriptions are useful for research but should not replace exact symbol text.
- Object sizes are target-sensitive. The 4-byte TLS records, 8-byte RTTI/guard records, and vtable sizes should not be generalized to other architectures or Solaris variants.
- Version node entries are represented as `OBJECT:0`. They look like data symbols but function as exported version markers in the baseline.
- Newer `GLIBCXX_3.4.31`, `.34`, and `.35` entries are small in count but high risk because they represent recently added ABI surface such as format, wait/notify, and newer string constructor symbols.

## Unresolved Cross-Chunk References

- The first entry at line 3508 is already within the `std::__cxx11::basic_string<wchar_t>` symbol family. The preceding chunk is needed to identify where that family begins and whether related `char` or earlier `wchar_t` string entries are grouped before this range.
- This range references legacy `std::basic_string`, legacy stream classes, and C++11 `std::__cxx11` variants. Earlier chunks likely contain the main definitions and additional overload groups for the legacy ABI side.
- Locale facet families are split across constructor/destructor functions, `has_facet`/`use_facet` helpers, `id` objects, guard variables, RTTI, typeinfo names, and vtables. Full facet coverage requires merging this chunk with earlier symbol ranges.
- The `OBJECT:0` version node list includes versions that may have function/object entries in other chunks. A per-file merge should reconcile which version nodes are used only here versus across the full baseline.
- The two TLS `std::call_once` state symbols depend on `__once_proxy`, atomic flag helpers, and threading support symbols that appear earlier in this chunk and may have related mutex/condition-variable exports in earlier chunks.
