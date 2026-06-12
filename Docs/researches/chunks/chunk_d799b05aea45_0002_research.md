# Chunk Research: chunk_d799b05aea45_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/baseline_symbols.txt`
Line range: 3514-6143

## Scope

This chunk is the final 2,630 lines of the SPARC64 GNU/Linux libstdc++ ABI baseline symbol list. It is declarative ABI data, not executable C++ source. Each line is a baseline export record consumed by libstdc++ ABI checking tools to compare the symbols produced by a build of `libstdc++.so` and `libsupc++.so` against the expected target baseline.

The chunk begins in the middle of the C++11 ABI wide-string export group, starting at `std::__cxx11::basic_string<wchar_t>::replace(...)`, and ends at the final object records for classic locale vtables. Since the source file itself has exactly 6,143 lines, this range also closes the complete baseline.

## APIs And Data Defined

The visible line format is:

- `FUNC:<mangled-symbol>@@<version-node>` for exported functions.
- `OBJECT:<size>:<mangled-symbol>@@<version-node>` for exported data objects.
- `OBJECT:0:<version-node>` for version-node marker records.

This range contains 1,129 `FUNC` records and 1,501 `OBJECT` records. The main exported API families visible here are:

- C++11 ABI string and stream types under `std::__cxx11`, including `basic_string<char/wchar_t>`, `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream`. The chunk includes constructors, destructors, assignment, `str`, `swap`, seeking, overflow/underflow, string mutation, and helper internals such as `_M_create`, `_M_mutate`, `_M_sync`, and `__xfer_bufptrs`.
- Locale facets and by-name facet implementations, both classic and `std::__cxx11`, including `collate`, `messages`, `numpunct`, `moneypunct`, `money_get`, `money_put`, and `time_get`. The records include constructors/destructors, virtual functions, facet `id` objects, guard variables, vtables, typeinfo, and typeinfo names.
- I/O stream and stringstream ABI support, including virtual/non-virtual thunks, RTTI records, construction vtables, and classic `std::basic_*stream` objects.
- CXXABI and libsupc++ exports, including `__cxa_*` helpers, `__dynamic_cast`, exception allocation/throw/rethrow helpers, delete operators, typeinfo objects and names for builtin types, decimal floating types, pointers, arrays, functions, classes, and pointer-to-member types.
- Standard library helper functions such as `_Rb_tree_*` rotations/rebalancing, `std::__throw_*`, `std::getline`, stream manipulators, `std::to_chars`/`from_chars` floating conversions, and `std::notify_all_at_thread_exit`.
- Newer GLIBCXX surfaces in this tail, including wait/notify internals, format internals, syncbuf mutex access, float16/bfloat16 charconv helpers, and `std::ios_base_library_init`.
- Exported objects for `std::numeric_limits` properties, locale category constants, `ios_base` flag constants, `std::future_category`, `std::pmr` vtables, codecvt vtables and facet ids, and `basic_string::npos`.

Version-node distribution is dominated by `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with additional records through recent nodes including `GLIBCXX_3.4.35`, plus CXXABI nodes through `CXXABI_1.3.15`. In this chunk, 2,367 records use `GLIBCXX_*` nodes and 263 records use `CXXABI*` nodes.

## Control Flow

There is no direct control flow in this file range. The effective control flow is in the external ABI tooling that reads this baseline:

1. The libstdc++ build produces an actual symbol dump for the target library.
2. ABI checking scripts parse each `FUNC` and `OBJECT` record from `baseline_symbols.txt`.
3. Mangled symbol names, object sizes, and version nodes are compared against the actual library exports.
4. Missing, added, resized, or version-moved symbols are reported as ABI changes.

The source order is still meaningful as generated output: records are grouped by symbol class/name/version and are expected to be stable enough for review. However, runtime library dispatch does not consult this file; it is a reference contract for build/test validation.

## State And Data Effects

The chunk does not define mutable runtime state by itself. It records the expected existence and size of runtime exported state in libstdc++/libsupc++:

- `OBJECT` size fields encode ABI-sensitive object sizes for RTTI, vtables, construction vtables, facet ids, guard variables, `numeric_limits` members, locale flags, and constants. On SPARC64 these sizes reflect the target ABI, pointer size, alignment, and vtable layout.
- The many 8-byte facet `id` and guard-variable records represent global locale/facet initialization state exported by the library.
- Vtable, RTTI, and typeinfo-name objects encode class hierarchy and exception/type identification ABI. Their presence and sizes are part of binary compatibility for existing linked programs.
- `FUNC` records encode callable exported entry points. The baseline records only their names and version nodes, not bodies or semantics.

Changing any record in this chunk changes the ABI contract for the SPARC64 Linux libstdc++ port, even though it does not change executable code directly.

## Dependencies

This data depends on the libstdc++ ABI extraction/generation machinery and on target-specific code generation for `sparc64-linux-gnu`. Important dependencies visible from the symbol families include:

- The GNU symbol-versioning scheme, especially `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_TM_1` version nodes.
- The Itanium C++ ABI mangling and runtime ABI used by libsupc++, visible in `_ZTI`, `_ZTS`, `_ZTV`, `_ZTT`, `_ZGV`, `__cxa_*`, and `__dynamic_cast` symbols.
- The dual ABI split between classic `std::basic_string`/streams and `std::__cxx11` string/stream/locale symbols.
- libstdc++ components for strings, streams, locales, codecvt, charconv, format, synchronization, PMR memory resources, futures, exception helpers, and red-black tree support.
- SPARC64-specific object sizes and symbol visibility. The same logical libstdc++ surface can have different object sizes or baseline contents on other target directories.

## Risks And Invariants

- Version nodes are part of the ABI. Moving a symbol from one `GLIBCXX_*` or `CXXABI_*` node to another can break binaries that require the old versioned symbol.
- Object sizes are target ABI commitments. A changed vtable, RTTI object, facet id, guard variable, or exported constant size may indicate class layout, pointer-size, alignment, or visibility drift.
- The `std::__cxx11` records are especially sensitive because they encode the newer string ABI introduced at `GLIBCXX_3.4.21` while the file also keeps classic ABI records. Accidentally dropping one side would break dual-ABI compatibility.
- Many constructors/destructors appear as both `C1`/`C2` or multiple destructor variants, and thunks appear separately from primary functions. These are not duplicates to remove; they correspond to distinct ABI entry points.
- Recent entries such as `GLIBCXX_3.4.31`, `GLIBCXX_3.4.32`, `GLIBCXX_3.4.34`, `GLIBCXX_3.4.35`, and `CXXABI_1.3.15` indicate newer exported surfaces. Backporting or regenerating this baseline with a different GCC/libstdc++ revision could legitimately change these but must be reviewed as a versioned ABI update.
- The file uses mangled names as the authoritative record. Demangled names are useful for analysis, but edits must preserve exact mangled spelling, size fields, and version suffixes.

## Unresolved Cross-Chunk References

- The beginning of `baseline_symbols.txt` is outside this chunk. Earlier lines contain the initial ABI records and the start of the `std::__cxx11::basic_string<wchar_t>` group that this range continues.
- The generation path for this baseline is not visible here; the relevant scripts and map files elsewhere in libstdc++ determine how these records are produced and validated.
- The implementation bodies for all listed functions and the definitions of the exported objects are outside this file, spread across libstdc++ and libsupc++ sources.
- ABI map files that assign symbols to `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_TM_1` nodes are not included in this chunk.
- Other target baseline files are needed to distinguish SPARC64-specific ABI shape from common libstdc++ ABI surface.
