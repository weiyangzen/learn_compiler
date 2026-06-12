# Chunk Research: chunk_a97db6664af1_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/hppa-linux-gnu/baseline_symbols.txt`
Line range: 1-3503

## Scope

This chunk is the first 3,503 lines of the HPPA GNU/Linux post-GCC-3.4 libstdc++ ABI baseline. The full file has 6,041 lines, so this range is a prefix of a larger symbol inventory rather than a complete per-target ABI definition.

Every line in this chunk is a `FUNC:` record. There are no variable/object records, type definitions, comments, executable statements, or local declarations in the visible range. The entries are exported dynamic symbols from libstdc++/libsupc++, recorded as Itanium-mangled symbol names plus ELF symbol version suffixes such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, and `@@CXXABI_1.3`.

The chunk begins with transaction clone symbols for standard exception types and C++ ABI exception/typeinfo support, then moves through libstdc++ debug-mode helpers, old-ABI `std::basic_string`/stream/locale facets, filesystem and chrono additions, and finally the C++11 ABI `std::__cxx11::basic_string` family. The line-range boundary stops in the middle of the wide `std::__cxx11::basic_string<wchar_t>` constructor group.

## APIs And Interfaces

The file does not define C++ APIs directly; it defines the ABI surface expected by the libstdc++ ABI checker for the `hppa-linux-gnu` target. Its practical interface is a line-oriented symbol baseline consumed by the libstdc++ testsuite.

Visible symbol families include:

- Transactional-memory clone entries for `std::logic_error`, `std::runtime_error`, `std::exception`, `std::bad_exception`, and derived standard exception constructors/destructors at `GLIBCXX_3.4.22` or `CXXABI_1.3.10`.
- Core C++ ABI implementation functions under `__cxxabiv1`, including type-info destructors and virtual helpers used for catches, upcasts, dynamic casts, pointer catches, and RTTI classification.
- GNU implementation namespaces: `__gnu_norm::_List_node_base`, `__gnu_debug::_Safe_iterator_base` / `_Safe_sequence_base`, `__gnu_parallel::_Settings`, and `__gnu_cxx` allocator, atomic, pool, terminate, and stdio filebuf helpers.
- Old ABI string symbols for `std::basic_string<char>` (`Ss`) and `std::basic_string<wchar_t>` (`SbIw...`), including copy-on-write `_Rep` helpers, constructors, assignment, append/insert/replace, and accessor/search methods.
- Stream and streambuf surfaces for `std::basic_ios`, `basic_istream`, `basic_ostream`, `basic_iostream`, file streams, string streams, `strstream`, and character/wide-character overload sets.
- Locale facet surfaces for `ctype`, `codecvt`, `collate`, `moneypunct`, `money_get`, `money_put`, `num_get`, `num_put`, `numpunct`, `time_get`, `time_put`, `messages`, and internal `__timepunct`.
- Newer library features layered into the ABI record, including `std::filesystem`, `std::chrono` time-zone database methods, `std::random_device`, `std::error_code` / `error_category`, `std::future_error`, `std::bad_weak_ptr`, `std::bad_function_call`, and rvalue `str()` overloads for C++11 string streams.
- C++11 ABI string symbols under `std::__cxx11::basic_string<char>` and `std::__cxx11::basic_string<wchar_t>`, including small-string-storage helpers, allocator hiders, string-view wrappers, `data()`, `reserve()`, range constructors, and mutating operations.

Most entries use the default-version marker `@@`; a small set uses single `@` compatibility aliases for older symbol versions, for example historical `basic_string` helper and stream `ignore`/`is_open` entries. In this chunk, the largest version groups are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with additional CXXABI and later GLIBCXX versions through `GLIBCXX_3.4.34`.

## Control Flow

There is no executable control flow in this text file. The only processing flow is external and test-driven:

1. The libstdc++ testsuite selects the architecture-specific baseline from `config/abi/post/hppa-linux-gnu/baseline_symbols.txt`.
2. The build-side `scripts/extract_symvers` tooling extracts the current shared library dynamic symbols into a comparable text format.
3. `testsuite/libstdc++-abi/abi.exp` downloads or passes the baseline and current symbol files to `testsuite_abi_check.cc`.
4. The ABI checker compares current symbols against the baseline, reporting missing, added, incompatible, or differently-versioned symbols.

Within this chunk, line order is part of the generated/stored baseline convention. The ABI checker treats entries as symbol records, not as a call graph. Any "control" implied by names such as `do_get`, `_M_extract`, `_M_insert`, constructors, destructors, or virtual facet functions belongs to the libstdc++ implementation elsewhere, not to this file.

## State And Data

The state represented here is immutable ABI expectation data for one target. Each record has three pieces of information:

- Kind: always `FUNC` in this range.
- Symbol identity: mangled C++ symbol name, preserving ABI-level spelling, overload signatures, constructor/destructor variants (`C1`, `C2`, `D0`, `D1`, `D2`), template instantiations, and namespace ABI tags.
- Version binding: the required CXXABI or GLIBCXX version node, with `@@` for the default exported version and occasional `@` for non-default historical aliases.

The chunk is highly stateful at the ABI level even though it has no runtime variables. Removing, renaming, reordering, or changing a version suffix changes the baseline against which HPPA libstdc++ builds are judged. The C++11 dual ABI is visible as parallel old-ABI `std::basic_string` symbols and newer `std::__cxx11::basic_string` symbols; both are expected to coexist for compatibility.

## Dependencies

Primary dependencies visible from repository context:

- `sources/gcc/libstdc++-v3/scripts/extract_symvers.in` and `scripts/extract_symvers.pl`, which produce current symbol lists in the same format.
- `sources/gcc/libstdc++-v3/testsuite/libstdc++-abi/abi.exp`, which locates `baseline_symbols.txt`, extracts current symbols from `libstdc++.so`, builds/runs the ABI checker, and feeds it the current and baseline files.
- `sources/gcc/libstdc++-v3/testsuite/util/testsuite_abi_check.cc` and related utility code, which parse and compare symbol records.
- libstdc++ symbol-version configuration under `config/abi/pre/*.ver` plus configure logic for `--enable-symvers`, because the version nodes recorded here must match the linker version script and actual exported shared library.
- HPPA GNU/Linux ABI details: this baseline is target-specific, so word size, ABI quirks, libgcc/libsupc++ behavior, and enabled library features all affect the symbol set.

The reportable APIs themselves depend on many implementation files outside this chunk: exception classes, RTTI runtime, locale facets, streams, filesystem, chrono, random, allocator, debug-mode containers, and string implementations.

## Risks

This file is an ABI contract, so small textual changes can have outsized test impact. A symbol removed from the baseline can hide a binary compatibility regression; a symbol added without being present in the built library can make `check-abi` fail; and an incorrect version node can misrepresent which old binaries are supported.

The visible range mixes default and non-default symbol versions. Converting `@` to `@@`, dropping a compatibility alias, or normalizing suffixes mechanically would change ABI semantics.

The dual ABI string entries are especially sensitive. Old `std::basic_string` copy-on-write symbols and new `std::__cxx11::basic_string` symbols intentionally coexist. Treating them as duplicates would be wrong.

Many mangled names differ only by constructor/destructor variant, character type, allocator/reference qualifier, ABI tag, or version node. Manual editing is error-prone because demangled names can collapse distinct ABI records into superficially similar C++ names.

The chunk boundary is not semantic. Line 3503 ends during the C++11 wide-string constructor block, so any per-file conclusion based only on this chunk would be incomplete.

## Unresolved Cross-Chunk References

Lines 3504-6041 continue the same baseline and are required to complete the HPPA symbol inventory. The immediate continuation should finish `std::__cxx11::basic_string<wchar_t>` constructors/destructors/operators and then likely proceed into remaining function, object, typeinfo, vtable, and compatibility records.

This chunk has no `OBJECT`, `TLS`, typeinfo object, vtable, or global data records; those may appear in later chunks and are needed for a complete ABI summary.

Cross-checking whether every symbol here is still intentionally exported requires comparing against the generated `current_symbols.txt` from a built HPPA libstdc++. That generated current-symbol file is outside this source chunk.

The exact implementation bodies for each symbol are in many libstdc++ and libsupc++ sources outside this baseline. This chunk only records that the symbols are part of the expected exported ABI for this target.
