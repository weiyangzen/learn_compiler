# Chunk Research: chunk_8703ea05a18e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64le-linux-gnu/baseline_symbols.txt`
Line range: 3260-6736

## Scope

This chunk is the second and final slice of the `powerpc64le-linux-gnu` libstdc++ ABI baseline symbol list. The source file has 6,736 lines total, so this range runs from a mid-file symbol boundary through the physical end of the baseline.

The content is data, not executable source. Each line records an exported dynamic symbol expected from the libstdc++/libsupc++ build for this target. The ABI test machinery compares a freshly built library's exported symbols against this baseline to detect removals, version changes, object-size changes, or unexpected additions.

## APIs And Symbols Covered

- The chunk contains 3,477 baseline records: 1,836 `FUNC` records and 1,641 `OBJECT` records.
- Function records use the shape `FUNC:<symbol>@<version>` or `FUNC:<symbol>@@<default-version>`.
- Object records use the shape `OBJECT:<size>:<symbol>@<version>` for exported data/RTTI/vtables/guards, plus `OBJECT:0:<version-node>` records near the end for version definitions.
- The function half runs from line 3260 through line 5095. The object/version-node half starts at line 5096 and continues through line 6736.
- The visible API families include locale facets and caches, iostream and stringstream specializations, `condition_variable`, atomic futex helpers, codecvt UTF conversion bases, `std::chrono` clocks and time-zone database entry points, `std::pmr` memory resources, `std::__cxx11` string/stream/locale APIs, format support helpers, `to_chars`/`from_chars` floating-point conversion helpers, allocation/deallocation operators, C++ exception ABI functions, math wrappers, RTTI objects, vtables, VTTs, typeinfo names, facet ids, guard variables, and static data such as `npos` and category singletons.
- The powerpc64le long-double ABI surface is explicit: `GLIBCXX_LDBL_*`, `CXXABI_LDBL_*`, `std::__gnu_cxx_ldbl128`, and `long double` math/conversion records are present.
- IEEE 128-bit floating-point support is also explicit through `GLIBCXX_IEEE128_*`, `CXXABI_IEEE128_*`, `std::__gnu_cxx_ieee128`, and `__ieee128` conversion/facet records.
- Version coverage spans old and new libstdc++ ABI nodes, with many records at `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, `GLIBCXX_3.4.26`, `GLIBCXX_3.4.29`, `GLIBCXX_3.4.31`, `GLIBCXX_3.4.34`, and `GLIBCXX_3.4.35`; C++ ABI records include `CXXABI_1.3` through newer nodes such as `CXXABI_1.3.17`, plus target-specific `CXXABI_LDBL_1.3`, `CXXABI_IEEE128_1.3.13`, and `CXXABI_TM_1`.
- The last section contains 65 `OBJECT:0:` records naming ABI version nodes. These are not ordinary exported data objects with storage size; they preserve the expected version-definition namespace in the baseline.

## Control Flow

There is no runtime control flow in this chunk. Its control role is external and data-driven:

1. The libstdc++ build/test process builds shared libraries for the target.
2. ABI-check scripts collect and normalize exported dynamic symbols, symbol versions, object sizes, and version nodes from those libraries.
3. The normalized result is compared against this baseline file.
4. A mismatch reports an ABI change for maintainers to investigate, accept by regenerating baselines, or reject by fixing the implementation/export map.

The ordering is meaningful for deterministic diffs and for generated baseline comparisons, even though no branch or call graph is encoded directly in the file.

## State And Data Effects

- This chunk mutates no program state at runtime.
- As repository state, it is part of the expected ABI contract for `powerpc64le-linux-gnu`.
- Each `FUNC` line constrains the presence and symbol-version binding of a callable export.
- Each nonzero `OBJECT` line constrains both presence/version and the recorded size of an exported object, vtable, typeinfo object, VTT, guard variable, facet id, category singleton, or static data member.
- The `@@` default-version marker versus single `@` non-default-version marker is semantically important. For example, the chunk includes compatibility aliases such as old and new versions of selected stream iterator and condition-variable symbols.
- Object sizes are target-sensitive. Sizes such as vtable byte counts, RTTI object sizes, and `long double`/IEEE128-related entries reflect the powerpc64le ABI and should not be generalized to other targets.
- Because this is the final chunk, it also closes the file's version-node inventory; missing tail records could hide entire version namespaces from ABI comparison.

## Dependencies

- Produced and consumed by GCC/libstdc++ ABI baseline tooling under `libstdc++-v3/config/abi`; exact driver scripts and makefile rules are outside this chunk.
- Depends on the GNU/ELF dynamic symbol and symbol-versioning model: mangled names, `@`/`@@` version suffixes, and version-node definitions are all ELF ABI concepts.
- Depends on the Itanium C++ ABI mangling and RTTI/vtable naming scheme (`_ZTV`, `_ZTI`, `_ZTS`, `_ZTT`, `_ZGV`, `__cxa_*`, allocation operator encodings).
- Depends on the libstdc++ version scripts and implementation sources that actually export these records. Visible symbol families point to implementation areas such as locale, iostreams, string, chrono/time-zone database, memory resources, format, charconv, atomics/threading, exception handling, and math compatibility wrappers.
- Depends on target configuration for powerpc64le GNU/Linux, especially long-double mode and IEEE 128-bit floating-point support.
- The readable C++ API names require demangling tools such as `c++filt`; the file itself stores raw linker symbol names.

## Risks And Invariants

- Manual edits are high risk. Removing or renaming a line can either mask an ABI regression or force false ABI failures.
- The distinction between `@` and `@@` must be preserved. Changing default-version binding is an ABI-affecting change even when the mangled symbol name is unchanged.
- The `OBJECT:<size>:` field is part of the contract. Regenerating on a host with different target flags, long-double mode, or layout assumptions can produce misleading diffs.
- The zero-sized `OBJECT:0:<version>` entries are sentinel version-node records, not missing-size bugs. Treating them as malformed ordinary objects would corrupt analysis.
- The file is sorted in the normalized baseline order: function exports first in this range, then object/version records. Reordering may create noisy diffs or confuse simple line-oriented checks.
- Many constructor/destructor and thunk records appear duplicated after demangling because C++ ABI variants have distinct mangled names. They should not be deduplicated by demangled spelling.
- ABI additions at recent nodes such as `GLIBCXX_3.4.35` are intentional compatibility boundaries. Moving them to older nodes, or vice versa, changes which consumers can bind to them.
- The chunk starts mid-baseline at a valid symbol line, but it does not include earlier exported symbols from the same target file. Whole-file ABI conclusions require merging with chunk 0001.

## Unresolved Cross-Chunk References

- Lines 1-3259 are outside this chunk and contain the earlier half of the same baseline. They are needed for a complete inventory of exported symbols.
- The generation path for `baseline_symbols.txt`, including the exact normalization script and target library build flags, is not visible in this data chunk.
- The version scripts that decide symbol-node placement are outside this file.
- Implementation sources for the recorded APIs are outside this chunk, so behavioral semantics of `std::chrono`, `std::pmr`, locale facets, charconv, format, and exception helpers are inferred only from symbol names.
- The ABI test driver that interprets `FUNC`, `OBJECT`, size fields, default versions, and `OBJECT:0` version-node entries is not included here.
- Cross-target comparison baselines are outside this range; target-specific differences for powerpc64le long-double and IEEE128 support require checking sibling baseline files.
