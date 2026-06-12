# Chunk Research: chunk_a9f4ab038b8c_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/s390-linux-gnu/baseline_symbols.txt`
Line range: 3431-6084

## Scope

This chunk is the tail of the s390 GNU/Linux libstdc++ ABI baseline symbol file. It is not executable C++ source; it is a generated/exported ABI manifest used by libstdc++ ABI checks to compare the currently built shared library against the expected public symbol set for this target.

The range contains 2,654 symbol records:

- 1,172 `FUNC` records from lines 3431-4602.
- 1,482 `OBJECT` records from lines 4603-6084.

The chunk starts in the middle of the `std::__cxx11::basic_string<char>` function export cluster and ends at EOF with small 8-byte RTTI/VTT/typeinfo-related objects.

## Record Format and APIs

Visible records use two primary formats:

- `FUNC:<symbol>@@<version>` or occasionally `FUNC:<symbol>@<version>` for exported functions and versioned compatibility aliases.
- `OBJECT:<size>:<symbol>@@<version>` for exported data objects, with the recorded object size in bytes.

The "APIs" in this file are ABI-level exports rather than source-level functions. They include mangled C++ names, C symbols such as `tanl`, ABI runtime symbols, and version nodes such as `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `CXXABI_1.3`, and `GLIBCXX_LDBL_3.4`.

Major version-node counts visible in this chunk:

- `GLIBCXX_3.4`: 1,275 records.
- `GLIBCXX_3.4.21`: 758 records, dominated by the C++11 ABI namespace `std::__cxx11`.
- `CXXABI_1.3`: 161 records.
- `GLIBCXX_LDBL_3.4`: 84 records for long-double/ldbl128-specific exports.
- `GLIBCXX_3.4.26`: 68 records, including newer `string_view`, filesystem, `char8_t`/Unicode codecvt, and related C++17/C++20-era ABI additions.
- Additional smaller groups cover `GLIBCXX_3.4.6`, `.9`, `.10`, `.11`, `.14`, `.15`, `.17`, `.19`, `.20`, `.22`, `.23`, and CXXABI minor versions through `CXXABI_1.3.12`.

## Function Export Surface

The function section covers these main API families:

- `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>` constructors, destructors, assignment, concatenation, iterators, mutation helpers, allocator helpers, `string_view` bridge helpers, and internal `_M_*` operations. The chunk begins in the `char` constructor/operator portion and then contains the full visible `wchar_t` cluster.
- `std::__cxx11::basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` for `char` and `wchar_t`, including constructors, destructors, move/swap, `str`, seek, sync, overflow/underflow, and buffer pointer transfer helpers.
- `std::__cxx11` locale facets and by-name facets, including `collate`, `numpunct`, `moneypunct`, `time_get`, `money_get`, `money_put`, `messages`, and their `char`/`wchar_t` variants.
- Legacy non-`__cxx11` locale facets, codecvt facets, iostream/stringstream/streambuf facets, and facet lookup wrappers such as `std::has_facet` and `std::use_facet`.
- Exception and error machinery, including constructors/destructors and methods for `logic_error`, `runtime_error`, `system_error`, `future_error`, `regex_error`, `ios_base::failure`, nested exceptions, bad casts, allocation errors, and related error categories.
- Future/thread support symbols, including shared state/result bases and thread state exports.
- CXXABI and runtime symbols for exceptions, RTTI, guard variables, array allocation cookies, demangling-related ABI support, and transaction-memory ABI marker `CXXABI_TM_1`.
- Long-double compatibility exports under `__gnu_cxx_ldbl128`, especially `num_get`, `num_put`, `money_get`, and `money_put` facets.
- Mathematical long-double aliases near the end of the function section, ending with `tanl@GLIBCXX_3.4` at line 4602.

Because this is a baseline file, these function entries do not define implementations. They pin the expected externally visible function names and version tags emitted by the s390 libstdc++ shared library.

## Object Export Surface

The object section starts at line 4603 with version marker objects and then lists public data symbols grouped mostly by object size. Major visible object families include:

- ABI version nodes and marker objects such as `CXXABI_1.3`, `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, and `GLIBCXX_LDBL_3.4`.
- RTTI objects, typeinfo names, vtables, and VTTs for standard exception types, locale facets, stream classes, filesystem errors, future/thread internals, codecvt facets, and ABI runtime types.
- Static facet IDs and guard variables for locale facets, including both legacy `std::` and C++11 ABI `std::__cxx11` variants.
- `std::numeric_limits` constants for built-in integral and floating types, including 1-byte boolean-like traits and 4-byte constants such as digits, radix, exponent limits, denorm style, and rounding style.
- `std::ios_base` flag/openmode/seekdir/state objects such as `in`, `out`, `app`, `trunc`, `beg`, `cur`, `end`, `goodbit`, `badbit`, `failbit`, formatting flags, and related constants.
- `std::locale` category constants and ctype table-size/id exports.
- `std::__cxx11::basic_string<char/wchar_t>::npos` and other compatibility data symbols.
- Long-double `__gnu_cxx_ldbl128` facet IDs, vtables, typeinfo names, and guard variables.
- Filesystem-related objects for `std::filesystem::filesystem_error` and its C++11 ABI variant under `GLIBCXX_3.4.26`.

Observed object categories from demangled names include roughly 508 typeinfo records, 237 typeinfo-name records, 185 vtables, 27 VTTs, 48 guard variables, 481 `numeric_limits` records, 115 facet/category ID records, 65 codecvt-related records, and 40 ldbl128-related records.

## Control Flow

There is no runtime control flow in this chunk. The practical control flow is the libstdc++ ABI validation flow:

1. Build or inspect the target `libstdc++.so` for s390 GNU/Linux.
2. Extract exported dynamic symbols, their symbol type, object size where relevant, mangled name, and ELF symbol version.
3. Compare that extracted symbol list against this baseline.
4. Treat missing symbols, unexpected new symbols, changed object sizes, or changed version nodes as ABI-significant differences unless the baseline is intentionally regenerated.

Within the file, ordering is meaningful for readability and reproducibility but not algorithmic execution. The chunk has a hard record-kind transition from `FUNC` to `OBJECT` between lines 4602 and 4603.

## State and Data

The state represented by this chunk is the target ABI contract:

- Exported function names and their exact GLIBCXX/CXXABI symbol versions.
- Exported object names, exact byte sizes, and symbol versions.
- Coexistence of old ABI `std::` exports and new ABI `std::__cxx11` exports.
- Architecture/configuration-specific ABI details for s390, including 4-byte object sizes for many constants and ldbl128-specific version namespaces.

The file does not mutate state. Its effect comes from being consumed by tests and release tooling that enforce symbol stability.

## Dependencies

This chunk depends on several external contracts:

- ELF dynamic symbol versioning, including `@@` default-version syntax and single-`@` compatibility-version syntax.
- GCC/libstdc++ ABI version namespaces: `GLIBCXX_*`, `CXXABI_*`, and `GLIBCXX_LDBL_*`.
- Itanium C++ ABI mangling for constructors, destructors, RTTI, vtables, VTTs, typeinfo names, guard variables, and template instantiations.
- libstdc++ dual ABI conventions, especially `std::__cxx11` symbols introduced under `GLIBCXX_3.4.21`.
- s390 target ABI choices that affect symbol availability, object size, long-double handling, and which baseline file is selected.
- libstdc++ ABI checking scripts and build rules outside this file that parse and compare `baseline_symbols.txt`.

## Risks and Edge Cases

- The chunk begins mid-cluster, so the full `std::__cxx11::basic_string<char>` export family must be merged with the previous chunk to avoid undercounting or mischaracterizing that API group.
- Object sizes are ABI-significant. A source change that preserves a symbol name but changes an exported object's size can still break this baseline.
- Single-`@` compatibility aliases, such as the long-double math symbols near the function tail, should not be normalized blindly to `@@`; the distinction matters for default versus non-default symbol versions.
- The large `GLIBCXX_3.4` and `GLIBCXX_3.4.21` groups mix old and new ABI surfaces. Reordering or filtering by namespace alone can miss compatibility exports.
- CXXABI and GLIBCXX symbols are interleaved in the object tail. Tools that assume this file is only libstdc++ namespace symbols would miss runtime ABI entries.
- Long-double/ldbl128 symbols under `GLIBCXX_LDBL_3.4` and `CXXABI_LDBL_1.3` are target-configuration-sensitive and should be compared only against compatible s390 long-double configurations.
- Demangling is useful for research but the baseline itself must preserve exact mangled spelling. Regenerating from demangled names would lose constructor/destructor variants, ABI tags, and version syntax.
- `GLIBCXX_3.4.26` entries include newer library features such as filesystem errors, `char8_t`/Unicode codecvt specializations, and `string_view` bridges; removing feature configuration may appear as many missing symbols in this chunk.

## Unresolved Cross-Chunk References

- Lines before 3431 contain the beginning of the `std::__cxx11::basic_string<char>` cluster and all earlier symbol groups. The complete per-file ABI inventory must include that earlier range.
- The scripts or makefile targets that generate and consume `baseline_symbols.txt` are outside this chunk, so parsing behavior and failure reporting are inferred from libstdc++ ABI baseline conventions rather than visible here.
- Implementation definitions for every symbol are elsewhere in libstdc++ and libsupc++; this chunk only records exported ABI names.
- The target configuration that produced the s390 baseline, including long-double mode and enabled library features, is not encoded here beyond the resulting symbol/version set.
- Whether any symbol in this chunk is intentionally retained only for backward compatibility requires comparison with version scripts and adjacent baseline files outside this requested range.
