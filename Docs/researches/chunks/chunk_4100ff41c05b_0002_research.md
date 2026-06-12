# Chunk Research: chunk_4100ff41c05b_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-solaris/sparcv9/baseline_symbols.txt`  
Line range: 3508-6099

## Scope

This chunk is the tail of the SPARC V9 Solaris libstdc++ ABI baseline symbol list. The file ends at line 6099, so this range covers all remaining entries after line 3507. It contains 2,592 exported ABI records: 1,093 `FUNC` entries from lines 3508-4600, 1,497 `OBJECT` entries from lines 4601-6097, and 2 `TLS` entries at lines 6098-6099.

The entries are not executable source code. They are generated/maintained ABI inventory records consumed by libstdc++ ABI verification tooling. Each record identifies an exported symbol kind, optional object size, mangled symbol name, and symbol version such as `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.35`, or `CXXABI_1.3`.

## APIs and ABI Surface

The function section starts in the C++11 wide-string ABI surface. It lists `std::__cxx11::basic_string<wchar_t>` constructors, destructors, assignment operators, `operator[]`, and append operators. Most are versioned at `GLIBCXX_3.4.21`; newer visible additions include default-construction helper symbols at `GLIBCXX_3.4.35` and string-view wrapper constructors at `GLIBCXX_3.4.26`.

The largest visible function groups are locale, stream, and string-stream APIs:

- `std::__cxx11::collate_byname`, `messages_byname`, `numpunct_byname`, `time_get_byname`, and `moneypunct_byname` for `char` and `wchar_t`.
- `std::__cxx11::basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for `char` and `wchar_t`, including constructors, destructors, move assignment, `swap`, `str`, seek, buffer pointer, underflow/overflow, and pback hooks.
- `std::__cxx11` locale facets such as `collate`, `messages`, `numpunct`, `time_get`, `money_get`, and `money_put`, plus `std::use_facet` and `std::has_facet` instantiations for both old-ABI and `__cxx11` facet types.
- Classic `std::basic_ios`, stream, file stream, string stream, locale, message, numpunct, time, money, and codecvt-related APIs outside the `__cxx11` namespace.

The function list also includes non-locale library services:

- `std::to_chars` floating-point overloads for `float`, `double`, and extended floating type variants, mostly at `GLIBCXX_3.4.29`.
- `std::from_chars` and format/wait internals, including `std::__format::__do_vformat_to` and `std::__detail` wait/notify helpers at `GLIBCXX_3.4.35`.
- `std::__atomic0::atomic_flag`, free atomic flag functions, and `__once_proxy`.
- `std::__cxx1998::_List_node_base` list-link manipulation symbols.
- `operator new` and `operator delete` overloads, including nothrow, sized, and aligned allocation/deallocation.
- C++ ABI runtime functions such as `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_begin_catch`, `__cxa_guard_acquire`, vector construction/destruction helpers, `__dynamic_cast`, and `__gxx_personality_v0`.

The object section records exported data and metadata:

- Version marker nodes for `CXXABI_*`, `CXXABI_TM_1`, and `GLIBCXX_*`, including the visible `GLIBCXX_3.4.35` node.
- `std::placeholders` objects, many `std::numeric_limits<T>` static constants, locale category constants, `ios_base` format/open/state flags, string `npos` and old string representation constants.
- Standard stream globals such as `std::cin`, `std::cout`, `std::cerr`, `std::clog`, and wide stream equivalents, with SPARC V9 object sizes such as 272 or 280 bytes.
- RTTI artifacts: typeinfo objects (`_ZTI*`), typeinfo names (`_ZTS*`), vtables (`_ZTV*`), and construction vtables (`_ZTT*`) for C++ ABI classes, stream classes, facets, codecvt types, exception types, and `std::pmr::memory_resource`.
- Facet IDs and guard variables (`_ZGV*`) for lazy initialization of locale facet static data.

The final TLS entries export the thread-local once-call state:

- `TLS:8:_ZSt11__once_call@@GLIBCXX_3.4.11`
- `TLS:8:_ZSt15__once_callable@@GLIBCXX_3.4.11`

## Control Flow

There is no in-file control flow. The operational flow is external: ABI generation tools collect exported symbols from a built libstdc++ shared object, normalize each symbol into this `FUNC`, `OBJECT`, or `TLS` format, and compare the generated list against this baseline for the `sparc-solaris/sparcv9` multilib target.

Within this chunk the data is organized by symbol kind. Function exports appear first, object exports begin at line 4601, and TLS exports close the file. ABI checking depends on exact symbol spelling, kind, object size where present, and version tag. A mismatch in any of those fields can indicate an ABI break or an intentional baseline update.

## State and Invariants

The main persistent state represented here is the platform-specific ABI contract for 64-bit SPARC Solaris. Important invariants include:

- Mangled names are the authoritative identity; demangled C++ names are only interpretive aids.
- Symbol version tags are part of the contract. This chunk spans old base versions (`GLIBCXX_3.4`, `CXXABI_1.3`) through newer additions such as `GLIBCXX_3.4.35`.
- Object sizes are target-sensitive ABI data. The same logical symbol can have different size records on other architectures or ABIs.
- Old and new libstdc++ string/list/facet ABIs coexist. This chunk includes both classic `std::` symbols and `std::__cxx11` symbols.
- C++ ABI runtime entries and libstdc++ entries share the same baseline file, so compatibility checks cover both library API and language-runtime ABI.

## Dependencies

This baseline depends on the libstdc++ symbol extraction and ABI comparison machinery elsewhere in `libstdc++-v3/config/abi`. It also depends on the SPARC Solaris V9 build configuration, compiler ABI, linker symbol-versioning support, and the libstdc++ version script/export lists that decide which symbols are visible.

Semantic producers of these symbols are distributed across libstdc++ and libsupc++ sources, including string and string-stream implementation files, locale/facet implementation, iostream initialization, memory resource support, charconv/format/wait internals, allocation operators, exception handling, RTTI, guard variables, and C++ ABI support routines.

The object records depend on target data layout. SPARC V9 pointer size, alignment, vtable layout, typeinfo layout, TLS model, and Solaris linker conventions all affect sizes and symbol availability.

## Risks and Edge Cases

This chunk is highly sensitive to accidental ABI churn. Adding, removing, renaming, hiding, or re-versioning any listed symbol changes the exported contract for this target.

Object-size entries are especially risky for cross-target edits. A change that is correct on one architecture may alter object sizes on SPARC V9 Solaris and require a deliberate baseline update.

The coexistence of old ABI and `std::__cxx11` entries means string, stream, locale, and facet changes can accidentally affect two parallel ABI surfaces. The visible `GLIBCXX_3.4.21` concentration marks the dual-ABI boundary for many `__cxx11` exports.

The chunk includes newer entries at `GLIBCXX_3.4.35`, including format and wait/notify internals. These symbols are easy to overlook because they are mixed into a long, mostly older baseline.

CXXABI and libsupc++ symbols such as exception, RTTI, guard, allocation, and personality routines are runtime-critical. Changes here affect compiled C++ program execution even when no libstdc++ container or iostream API is used directly.

Because the file is generated-style data, manual edits can introduce ordering, kind, size, or version mistakes that pass textual review poorly. Regenerating with the intended ABI tooling is safer than hand-maintaining individual entries.

## Unresolved Cross-Chunk References

The chunk starts at line 3508 in the middle of the full baseline, so earlier function exports for the same file are outside this report. The full per-file analysis must combine those earlier entries with this tail to describe the complete SPARC Solaris V9 ABI surface.

Definitions for the exported functions and objects are not in this file. Their implementations live in libstdc++ and libsupc++ source files outside this baseline.

The generation and comparison workflow for `baseline_symbols.txt` is outside this chunk. Adjacent ABI scripts and make/test rules are needed to describe exactly how this file is produced and validated.

Version-node relationships are only visible as flat `OBJECT:0` records here. The actual version script hierarchy that defines inheritance among `GLIBCXX_*` and `CXXABI_*` versions is external.

No later source lines exist after this range; the unresolved references all point backward to earlier chunks or outward to the ABI tooling and implementation sources.
