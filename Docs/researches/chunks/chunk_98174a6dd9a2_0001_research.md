# Chunk Research: chunk_98174a6dd9a2_0001

Source path: `sources/gcc/libstdc++-v3/config/abi/post/powerpc64-linux-gnu/baseline_symbols.txt`
Line range: 1-3455

## Scope

This chunk is the first 3,455 lines of the PowerPC64 GNU/Linux libstdc++ ABI baseline symbol manifest. It is not C++ implementation code; every visible line is a `FUNC:` record for one exported function symbol and its symbol-version node. The baseline is consumed by libstdc++ ABI checking machinery to compare the symbols produced by a build against the expected exported ABI for this target.

The requested range begins at the start of the file with module-initializer and transactional-memory clone symbols, then proceeds through CXXABI RTTI/exception support, debug-mode/list internals, allocator/filebuf/streambuf/string/locale/filesystem/chrono/thread/pmr APIs, and C++11 ABI namespace variants. The chunk ends in the middle of the `std::__cxx11::moneypunct<wchar_t, true>` constructor/destructor family; the destructors and the following `std::__cxx11::basic_string<char>` block start in the next chunk.

## APIs And Data Defined

- The chunk defines no functions or data structures in the compiler sense. It lists 3,455 exported ABI function entries, all prefixed with `FUNC:`.
- Each entry records a mangled ELF symbol and a version suffix such as `@@GLIBCXX_3.4`, `@@GLIBCXX_3.4.21`, `@@GLIBCXX_3.4.35`, `@@CXXABI_1.3`, or `@@GLIBCXX_LDBL_3.4`.
- `@@` marks the default version of a symbol, while single-`@` compatibility entries also appear for older non-default versions, for example selected `std::string`, `std::wstring`, stream, iterator, and `char_traits` symbols.
- The dominant version nodes in this range are `GLIBCXX_3.4` (1,610 entries), `GLIBCXX_3.4.21` (700), `GLIBCXX_3.4.26` (356), `GLIBCXX_LDBL_3.4` (184), `GLIBCXX_3.4.22` (69), and later additions through `GLIBCXX_3.4.35`.
- Early entries include `initializer for module std`, `initializer for module std.compat`, and transactional-memory clones for `std::exception`, `std::logic_error`, `std::runtime_error`, and derived standard exceptions.
- CXXABI entries cover `__cxxabiv1` type-info destructors and virtual dispatch hooks, `std::type_info`, `std::__exception_ptr::exception_ptr`, `std::nested_exception`, and array-new exception types.
- libstdc++ entries cover old ABI COW `std::string`/`std::wstring` symbols (`Ss` and `SbIw...`), new ABI `std::__cxx11::basic_string`, stringstream/stringbuf accessors, locale facets, filesystem path and iterator operations, chrono timezone APIs, thread and condition-variable support, polymorphic memory resources, and I/O stream internals.

## Control Flow

There is no runtime control flow in this text file. Its practical control flow is in the external ABI validation pipeline:

- A libstdc++ build exports symbols from shared libraries for this target.
- ABI tooling sorts or extracts exported symbols and compares them with this baseline.
- Matching entries confirm that required symbol names and version nodes are still present.
- Missing, renamed, incorrectly versioned, or unexpectedly added symbols become ABI check failures.

Within this chunk, ordering is lexical/symbol-list ordering rather than an execution sequence. Related symbols appear in groups because mangled names sort together: const member functions, constructors/destructors, overloads, old/new ABI variants, and compatibility/default version pairs cluster naturally.

## State And Data Effects

- The file itself is static manifest data and mutates no program state.
- In the build/test system it acts as expected state for the PowerPC64 Linux libstdc++ shared-library ABI.
- A change to any line can alter ABI-test outcomes: removing or changing a symbol can cause a regression report, while adding a symbol to the wrong target baseline can mask an accidental ABI export.
- Symbol-version suffixes encode compatibility state. For example, `GLIBCXX_3.4.21` marks the C++11 ABI transition era for many `std::__cxx11` symbols, `GLIBCXX_3.4.26` covers filesystem/pmr/string-view-era exports, `GLIBCXX_3.4.31` covers chrono timezone database exports, and `GLIBCXX_3.4.35` covers newer additions visible in this baseline.

## Dependencies

- The file belongs to libstdc++'s target-specific ABI baseline set under `libstdc++-v3/config/abi/post/powerpc64-linux-gnu`.
- Consumers are libstdc++ ABI check scripts and Makefile/test harness logic outside this chunk, not direct C++ callers.
- Correct interpretation depends on the platform ABI, mangling scheme, libstdc++ version map files, and the exported symbols from the built PowerPC64 GNU/Linux libstdc++ shared library.
- The mangled names depend on declarations and definitions across libstdc++ and libsupc++ sources, including exception/RTTI support, iostreams, locale facets, filesystem, chrono, thread primitives, debug-mode helpers, old and new string ABIs, and PMR resources.
- Long-double-specific entries use `GLIBCXX_LDBL_*` version nodes, reflecting PowerPC64 long-double ABI handling and associated facet overloads.

## Risks And Invariants

- ABI stability is the main invariant. Existing exported symbols and their version nodes must not be removed or rewritten unless an intentional ABI transition is being made with the corresponding version-map and baseline updates.
- The distinction between default `@@` and compatibility `@` versions is semantically significant. Accidentally changing either marker changes dynamic-linker symbol resolution expectations.
- Old ABI (`std::string` as `Ss`, `std::wstring` as `SbIw...`) and new ABI (`std::__cxx11`) symbols coexist deliberately. Treating duplicates as redundant would break dual-ABI compatibility.
- CXXABI and GLIBCXX namespaces are both present. Moving an exception, RTTI, or `exception_ptr` symbol between version namespaces would be an ABI break even if the demangled C++ name appears equivalent.
- PowerPC64 long-double exports under `GLIBCXX_LDBL_*` are target-sensitive. Porting symbols from another architecture baseline without checking long-double mode could produce false ABI expectations.
- Many symbols are internal-looking implementation details, such as `_M_*` helpers, facet caches, debug iterator bases, and stream buffer hooks, but they are still exported ABI in this baseline.
- The line range stops mid-family at line 3455. The immediately following lines 3456-3458 contain the remaining `std::__cxx11::moneypunct<wchar_t, true>` destructors, so per-family analysis must merge this chunk with the next range.

## Unresolved Cross-Chunk References

- Lines after 3455 continue the `std::__cxx11::moneypunct<wchar_t, true>` group and then begin `std::__cxx11::basic_string<char>` member symbols.
- Later chunks contain the remaining half of this ABI baseline, including additional `std::__cxx11` string, locale, stream, filesystem, regex, exception, typeinfo, vtable, object, and data symbols.
- The corresponding version scripts and generation/checking scripts are outside this chunk, so the exact producer of each baseline entry is not visible here.
- The source implementations that export these symbols are distributed across libstdc++, libsupc++, target configuration, and generated configuration files outside this text range.
- Any final per-file report should reconcile duplicated-looking old/new ABI entries, compatibility/default version pairs, and family splits at chunk boundaries rather than treating this first chunk as a complete ABI inventory.
