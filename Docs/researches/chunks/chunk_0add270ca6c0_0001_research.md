# Chunk Research: chunk_0add270ca6c0_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-linux-gnu/baseline_symbols.txt`
Line range: 1-3903

## Scope

This chunk is the first 3,903 lines of the SPARC GNU/Linux libstdc++ ABI baseline symbol list. The full file has 3,938 lines, so this range covers almost all of the file but stops before the final 35 object-symbol records.

The content is not executable C++ source. It is a generated or maintained ABI reference table consumed by libstdc++ ABI checking tools. Each line records one exported symbol expected from the target library build, including its symbol kind, optional object size, mangled name, and ELF symbol-version node.

Within this chunk there are 2,719 `FUNC` records followed by 1,184 `OBJECT` records. The transition from function symbols to object symbols occurs at line 2720.

## APIs And Data Defined

- The chunk defines the expected exported ABI surface for `sparc-linux-gnu` libstdc++/libsupc++ rather than defining implementation APIs.
- `FUNC:<symbol>@<version>` entries cover exported functions, methods, constructors, destructors, thunks, allocation functions, math wrappers, C++ ABI runtime entry points, and helper routines.
- `OBJECT:<size>:<symbol>@<version>` entries cover exported data symbols with expected byte sizes. These include version-node marker records, RTTI objects, typeinfo names, vtables, VTT tables, locale facet identifiers, guard variables, stream constants, and internal lookup tables.
- Most records are under `GLIBCXX_3.4` and related incremental `GLIBCXX_3.4.*` version nodes. The chunk also includes `CXXABI_1.3.*`, `CXXABI_LDBL_1.3`, `CXXABI_TM_1`, and `GLIBCXX_LDBL_*` records for ABI-runtime and long-double-specific exports.
- Major visible API clusters include:
  - `__cxxabiv1` RTTI and exception-handling support.
  - `__cxa_*`, `__dynamic_cast`, `__gxx_personality_v0`, and vector construction/destruction ABI routines.
  - `std::basic_string<char>`/`std::basic_string<wchar_t>` legacy ABI symbols.
  - iostream, streambuf, filebuf, stringstream, strstream, and stream manipulator symbols.
  - locale, codecvt, ctype, collate, numpunct, num_get, num_put, money, messages, and time facet symbols.
  - C++11-era exports for atomics, condition variables, futures, system/error categories, regex/future exceptions, and exception pointers.
  - SPARC/long-double ABI variants under `std::__gnu_cxx_ldbl128` and `GLIBCXX_LDBL_*`.
  - exported vtables/typeinfo/typeinfo-name objects such as `_ZTV*`, `_ZTI*`, and `_ZTS*`.

## Control Flow

There is no runtime control flow in this chunk. ABI tooling treats the file as ordered records:

- A baseline generation or comparison script reads each line and parses the leading kind (`FUNC` or `OBJECT`).
- For `FUNC` entries, the relevant invariant is the symbol spelling plus version binding.
- For `OBJECT` entries, the relevant invariants are symbol spelling, version binding, and the numeric size field.
- The parsed baseline is compared with symbols extracted from a built `libstdc++.so`/support library for the same target configuration.
- Missing symbols, changed symbol versions, unexpected default-version changes, and object-size mismatches are reported as ABI regressions or intentional ABI updates requiring baseline refresh.

The line order is useful for deterministic diffs and review, but the semantic consumer is the symbol/version/object-size set rather than a function call graph.

## State And Data Effects

- This chunk has no mutable runtime state and performs no I/O by itself.
- As repository data, it acts as persistent expected state for ABI validation on `sparc-linux-gnu`.
- Its `OBJECT` records encode expected ABI-visible data sizes. Visible sizes range from zero-sized version-node markers through small constants and RTTI objects up to 1028-byte prime-list tables.
- Its version tags encode compatibility history. Both single-`@` and double-`@@` forms appear, preserving non-default versus default symbol-version bindings where applicable.
- The baseline indirectly affects release and test outcomes: changing a record can turn ABI checker failures into passes or vice versa without changing any compiled implementation.

## Dependencies

- The file belongs to libstdc++'s target-specific ABI baselines under `libstdc++-v3/config/abi/post/sparc-linux-gnu/`.
- It depends on the symbol names emitted by the SPARC GNU/Linux libstdc++ build, including GCC's C++ ABI mangling, ELF symbol versioning, and target object layout.
- The version nodes referenced here depend on libstdc++ and libsupc++ version scripts that define `GLIBCXX_*`, `CXXABI_*`, `GLIBCXX_LDBL_*`, and related namespaces.
- The actual implementations of the listed symbols are distributed across libstdc++ and libsupc++ sources; this file only records the exported ABI result.
- Consumers depend on binutils-style symbol extraction tools and libstdc++ ABI-check scripts that understand `FUNC` and `OBJECT:<size>` record forms.

## Risks And Invariants

- This is an ABI contract file. Removing, renaming, re-versioning, or resizing a record may mask or introduce ABI compatibility failures.
- `@@` versus `@` is significant. Replacing a non-default version with a default version, or the reverse, changes dynamic linker binding semantics.
- Object sizes are architecture-sensitive. This SPARC baseline uses target-specific sizes for RTTI, vtables, facet IDs, guard variables, and tables; copying records from another architecture would be unsafe.
- Long-double entries are especially target-sensitive. The chunk includes `GLIBCXX_LDBL_*` and `CXXABI_LDBL_*` records tied to SPARC long-double ABI behavior.
- Several symbols intentionally appear with multiple version bindings, such as older and newer overloads or compatibility aliases. Deduplicating only by mangled name would lose ABI history.
- The file is almost but not entirely covered by this chunk. Line 3903 ends in the middle of the final typeinfo/object section; any whole-file analysis must include lines 3904-3938.
- Because the file is generated or mechanically maintained, manual edits should be checked against the ABI comparison workflow rather than judged by source-level readability.

## Unresolved Cross-Chunk References

- Lines 3904-3938 continue the final `OBJECT:8` typeinfo/VTT block after this chunk, including more `_ZTI*` and `_ZTT*` records.
- The version scripts that define the referenced `GLIBCXX_*`, `CXXABI_*`, and long-double version nodes are outside this chunk.
- The implementations that export the listed functions and objects are outside this baseline file.
- The ABI checker/parser that consumes this record format is outside the requested range.
- The process or generator used to refresh this baseline is not visible in the chunk.
