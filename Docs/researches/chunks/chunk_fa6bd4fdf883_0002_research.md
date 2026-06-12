# Chunk Research: chunk_fa6bd4fdf883_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/i386-linux-gnu/baseline_symbols.txt`
Line range: 3514-6102

## Scope and Role

This chunk is the tail of the i386 GNU/Linux libstdc++ ABI baseline symbol list. It is not executable source code; it is a sorted ABI contract consumed by libstdc++ ABI-check tooling to verify that a built shared library exports the expected symbols, symbol sizes for data objects, and version nodes.

The chunk contains 2,589 entries:

- 1,133 `FUNC` entries for exported functions.
- 1,456 `OBJECT` entries for exported data, RTTI, vtables, typeinfo names, guard variables, version-node sentinels, constants, and facet IDs.

Line 3514 starts inside the exported `std::__cxx11::basic_string<wchar_t>` symbol family, so the first part of that family is in the previous chunk. Line 6102 is the end of the file and ends in wide-stream construction table exports.

## APIs and ABI Surface

The visible API surface is an ABI manifest rather than declarations. Each line has one of these forms:

- `FUNC:<mangled-name>@@<version-node>` for exported functions.
- `OBJECT:<size>:<mangled-name>@@<version-node>` for exported objects whose expected byte size is part of the baseline.
- `OBJECT:0:<version-node>` for exported version-node markers such as `CXXABI_1.3`.

Major symbol families in this chunk include:

- New C++11 ABI string and stringstream exports under `std::__cxx11`, including `basic_string<wchar_t>`, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream` for `char` and `wchar_t`.
- Locale and facet exports for `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `time_put`, `money_get`, `money_put`, `ctype`, and `codecvt`, including both old `std::` and new `std::__cxx11` ABI forms.
- Iostream, streambuf, filebuf, fstream, strstream, and `ios_base` symbols, including vtables, typeinfo, typeinfo names, and construction vtables.
- Exception, allocation, RTTI, and C++ ABI runtime entry points such as `__cxa_*`, `__dynamic_cast`, `__gxx_personality_v0`, sized/aligned `operator new/delete`, and typeinfo/vtable objects under `__cxxabiv1`.
- Error and system categories, future/thread/chrono support, atomic flag helpers, `from_chars`/`to_chars`, PMR memory-resource exports, filesystem error RTTI/vtables, and newer synchronization/format support.
- `std::numeric_limits` static data for many fundamental, character, decimal, and floating types.

Version nodes represented in this range span the long-lived ABI history: `GLIBCXX_3.4`, later `GLIBCXX_3.4.*` additions through `GLIBCXX_3.4.35`, `CXXABI_1.3` through later `CXXABI_1.3.*` additions, `CXXABI_FLOAT128`, and `CXXABI_TM_1`.

## Control Flow

There is no runtime control flow in this file. Operationally, the control flow is external:

- ABI tooling reads the baseline line by line.
- Each entry is classified as `FUNC` or `OBJECT`.
- The mangled symbol name, expected object size when present, and version node after `@@` are compared against the symbols emitted by the just-built libstdc++/libsupc++ shared objects for the i386-linux-gnu target.
- Any missing symbol, changed object size, unexpected version movement, or incompatible extra/removal result becomes an ABI-check failure or requires an intentional baseline update.

The file ordering groups related mangled-name ranges, so chunk boundaries are not semantic boundaries. This chunk begins mid-family in `basic_string<wchar_t>` and later transitions from `FUNC` entries to `OBJECT` entries at line 4647.

## State and Data Dependencies

State encoded by this chunk:

- Symbol kind: `FUNC` versus `OBJECT`.
- For objects, expected byte size on the i386 ABI. Examples include 1-byte boolean/static constants, 4-byte facet IDs and `numeric_limits` integer constants, 8-byte typeinfo references/guard variables, and larger vtables/typeinfo-name objects.
- Symbol version node, which records when an export entered or moved in the public ABI.
- Mangled names, including ABI-tagged names such as `std::__cxx11` and `B5cxx11`.

External dependencies:

- The baseline is architecture-specific to `config/abi/post/i386-linux-gnu`; sizes and symbol sets are not portable to other targets.
- Correct interpretation depends on the libstdc++ ABI-check scripts and the toolchain's demangler/linker symbol-version support.
- The mangled names depend on libstdc++ headers, template instantiations, libsupc++ runtime code, locale model, floating-type support, and configure-time target features such as float128/decimal/floating extensions.
- `GLIBCXX_*` and `CXXABI_*` version scripts elsewhere define the authoritative version-node hierarchy; this file records the post-build baseline for this target.

## Risks and Edge Cases

- The chunk has a dense mix of historical and current symbols. Removing or renaming a line can silently describe an ABI break rather than a harmless cleanup.
- `OBJECT:<size>` entries are i386-sensitive. Reusing this baseline for a different word size or ABI would create false failures because typeinfo, vtable, guard, and static data sizes differ across targets.
- New C++11 ABI symbols (`std::__cxx11` and ABI tags) coexist with legacy `std::` symbols. A change may need to preserve both families for backward compatibility.
- Version nodes are as important as symbol names. Moving a symbol from one `GLIBCXX_*` or `CXXABI_*` node to another changes dynamic-linker compatibility even when the mangled name is unchanged.
- The line range starts mid-`basic_string<wchar_t>` export group, so analysis of overload completeness must include the preceding chunk.
- The `OBJECT:0:CXXABI_*` version-node marker block starts in this chunk. These are not ordinary C++ objects; tooling must treat them as version-node exports rather than mangled data symbols.
- Float and decimal typeinfo entries use target-feature-sensitive manglings such as `DF128_`, `DF16_`, and `g` with `CXXABI_FLOAT128`; availability may depend on configured compiler/runtime support.
- Many entries are RTTI/vtable/typeinfo-name artifacts (`_ZTI*`, `_ZTS*`, `_ZTV*`, `_ZTT*`, `_ZGV*`). They look mechanical but are ABI-visible and must stay synchronized with class layout and emitted key functions.

## Unresolved Cross-Chunk References

- Lines before 3514 contain the start of the `std::__cxx11::basic_string<wchar_t>` function set and are needed to verify the full overload family.
- Earlier chunks likely contain the first half of this same baseline, including additional `std::__cxx11::basic_string<char>`, container, filesystem, regex, thread, and other libstdc++ exports.
- The version-script definitions that assign symbols to `GLIBCXX_*`, `CXXABI_*`, `CXXABI_FLOAT128`, and `CXXABI_TM_1` nodes are not in this chunk.
- The ABI comparison scripts that parse `FUNC`/`OBJECT` records and enforce object sizes are outside this file.
- Implementations for all exported functions and emitted RTTI/vtables live throughout libstdc++-v3/libsupc++; this chunk only records the expected post-build exported surface.
