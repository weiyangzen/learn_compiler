# Chunk Research: chunk_14cfcc8be6c1_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/riscv64-linux-gnu/baseline_symbols.txt`  
Line range: 1-3513

## Scope

This chunk is the first 3,513 lines of the RISC-V 64-bit GNU/Linux libstdc++ ABI baseline symbol list. It is not C++ implementation code; it is test/reference data consumed by libstdc++ ABI checking machinery to verify that a built shared library exports the expected versioned symbols for this target.

Every visible line is a function export record with the shape `FUNC:<mangled-symbol>@@<symbol-version>`. The chunk begins with C++ module initializer and transactional-memory clone entries, then covers CXXABI runtime type-info helpers, `__gnu_*` support internals, old-ABI `std::basic_string`, filesystem, locales, iostream/stringstream facets, exception and thread-related APIs, and a large part of new-ABI `std::__cxx11::basic_string<char>` plus the beginning of `std::__cxx11::basic_string<wchar_t>`.

## APIs And Data Defined

- The chunk contributes 3,513 exported function-symbol expectations to the RISC-V libstdc++ baseline.
- No standalone API, function body, variable definition, or executable statement is defined here. The public surface is the text data itself.
- All entries in this range are `FUNC` entries. No `OBJECT`, `TLS`, `NOTYPE`, size, or weak-marker records are visible in the chunk.
- Symbol versions present in this range include `CXXABI_1.3` through `CXXABI_1.3.17` and `GLIBCXX_3.4` through `GLIBCXX_3.4.35`.
- The dominant versions in this chunk are `GLIBCXX_3.4` with 1,584 entries and `GLIBCXX_3.4.21` with 919 entries. Recent visible additions include `GLIBCXX_3.4.35` entries for C++ modules, debug safe-iterator const overloads, `std::basic_string::ends_with`, and constrained/default-constructor related string symbols.
- Lines 1-2 record module initializer symbols for `std` and `std.compat`.
- Lines 3-71 record transactional-memory clone symbols for standard exception constructors, destructors, and `what()` methods.
- Lines 72-101 record CXXABI type-info class destructors for enum, array, class, pointer, function, single-inheritance, virtual-multiple-inheritance, fundamental, and pointer-to-member RTTI types.
- Lines 102-180 include `__gnu_norm`, `__gnu_debug`, `__gnu_parallel`, and `__gnu_cxx` list, debug-iterator, pool allocator, stdio filebuf, terminate-handler, and allocation-helper symbols.
- The middle of the chunk records const member functions for old-ABI `std::basic_string`, filesystem path and iterator APIs, locale facets, stringstream/stringbuf, codecvt facets, num/money/time facets, and many exception/system/thread/library helper functions.
- Lines near 3400-3513 are new-ABI `std::__cxx11::basic_string` entries, ending inside the `wchar_t` replacement overload family.

## Control Flow

There is no runtime control flow in this file. ABI test control flow treats this chunk as ordered baseline data:

- libstdc++ ABI tooling obtains the dynamic symbol table from a target library build.
- The symbol data is normalized into records comparable to this file's `FUNC:<symbol>@@<version>` form.
- The normalized build output is diffed against this target-specific baseline.
- A missing, renamed, newly exposed, or differently versioned symbol is reported as an ABI change.

Within the data ordering, the chunk is grouped mostly by mangled name sort order rather than by source file or library component. This means related C++ APIs can appear in separate regions when old-ABI and `std::__cxx11` manglings differ.

## State And Data Effects

- This file has no runtime state and performs no mutation.
- The data affects test state indirectly: each line is an expected exported symbol for the `riscv64-linux-gnu` libstdc++ shared library ABI.
- Symbol versions encode compatibility contracts. For example, old string and locale APIs often remain under `GLIBCXX_3.4`, new-ABI `std::__cxx11` string APIs mostly use `GLIBCXX_3.4.21`, filesystem APIs use `GLIBCXX_3.4.26`, stringstream `view()`/allocator accessors use `GLIBCXX_3.4.29`, selected time parsing helpers use `GLIBCXX_3.4.30`, string allocation/replace helpers use `GLIBCXX_3.4.31` to `GLIBCXX_3.4.34`, and module/string additions appear under `GLIBCXX_3.4.35`.
- The RISC-V LP64 ABI is visible in manglings that use `m` for `unsigned long`/`size_t` and `l` for `long` in signatures such as string sizes and filebuf seek/count operations. That differs from 32-bit target baselines.
- The chunk records both public standard-library APIs and implementation-detail symbols under `__gnu_cxx`, `__gnu_debug`, `__cxxabiv1`, and private-looking `std` members. ABI checking treats them as exported compatibility surface if present in the baseline.

## Dependencies

- The baseline belongs to `libstdc++-v3/config/abi/post/riscv64-linux-gnu`, so it depends on the configured libstdc++ target tuple and target ABI.
- The data depends on libstdc++ symbol-version scripts and ABI maps that assign `GLIBCXX_*` and `CXXABI_*` versions.
- The mangled names depend on the Itanium C++ ABI name-mangling scheme used by GCC targets including RISC-V GNU/Linux.
- ABI verification depends on binutils or equivalent symbol-reading tools such as `readelf`, `nm`, or `objdump`, plus libstdc++ test scripts that canonicalize and compare exported symbols.
- Demangling for human inspection depends on tools such as `c++filt`; the checked-in data remains mangled to avoid ambiguity and match dynamic symbol tables.

## Risks And Invariants

- This is an architecture-specific ABI contract. Removing, renaming, or changing the version suffix of any line can mask a real ABI regression or create a false test failure.
- The file is generated or mechanically maintained from exported library symbols; manual edits are risky unless paired with the intended ABI update process and target validation.
- Symbol ordering matters for stable diffs and generated comparison output. Sorting with the wrong locale, demangling and remangling, or regrouping by component would create noisy or incorrect baselines.
- Version suffixes are as important as symbol names. A symbol moved from `GLIBCXX_3.4.21` to a later version, or from `CXXABI_*` to `GLIBCXX_*`, would change the dynamic linker's compatibility behavior.
- RISC-V ABI details are embedded in the mangled signatures. Copying entries from another architecture can silently introduce wrong parameter-width encodings.
- The chunk contains both old and new string ABI symbols. Treating `std::basic_string` and `std::__cxx11::basic_string` entries as duplicates would be incorrect; they represent different ABI surfaces.
- Lines 3400-3513 stop in the middle of the `std::__cxx11::basic_string<wchar_t>` overload sequence, so this chunk alone cannot establish full coverage for that class.

## Unresolved Cross-Chunk References

- Lines 3514 onward continue the `std::__cxx11::basic_string<wchar_t>` replacement, constructor, assignment, and related overload set.
- Later chunks are needed to cover non-function records if present, vtables, typeinfo objects, iostream globals, exception objects, locale statics, allocator globals, and any remaining `GLIBCXX_*` or `CXXABI_*` symbol families.
- The generation path for this baseline is outside the chunk; the relevant ABI scripts and version maps must be inspected separately to identify how these symbols were produced.
- Source implementations for the listed APIs are outside this file, spread across libstdc++ and libsupc++ headers/sources.
- Test harness behavior that consumes this baseline is outside the chunk, so exact diff formatting, suppression rules, and update workflow must be resolved from adjacent libstdc++ ABI test infrastructure.
