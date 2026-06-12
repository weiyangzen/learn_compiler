# Chunk Research: chunk_7e22f8961128_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc64-linux-gnu/32/baseline_symbols.txt`
Line range: 3514-6079

## Scope

This chunk is the tail of the SPARC64 GNU/Linux 32-bit libstdc++ ABI baseline symbol list. It begins in the middle of the `std::__cxx11::basic_string<wchar_t>` function set and runs through the end of the file at line 6079. The visible records are generated ABI inventory rows, not C++ implementations.

The chunk contains 2,566 symbol records: 1,129 `FUNC` rows, 1,437 `OBJECT` rows, and 54 zero-sized version-node `OBJECT:0:` rows. The dominant exported versions are `GLIBCXX_3.4` and `GLIBCXX_3.4.21`, with later additions through `GLIBCXX_3.4.35` and C++ ABI nodes through `CXXABI_1.3.15` plus `CXXABI_TM_1`.

## APIs And Data Contract

Each row is part of the ABI checking contract for this target:

- `FUNC:<mangled-name>@@<version>` records an exported function symbol and its default symbol version.
- `OBJECT:<size>:<mangled-name>@@<version>` records an exported object/data symbol with its expected byte size on the 32-bit SPARC ABI.
- `OBJECT:0:<version-node>` records exported version nodes such as `GLIBCXX_3.4.35`, `CXXABI_1.3.15`, and `CXXABI_TM_1`.

The main visible API families are:

- C++11 ABI string and string stream symbols under `std::__cxx11`, including wide-string `replace`, `reserve`, constructors/destructors, assignments, `basic_stringbuf`, `basic_stringstream`, `basic_istringstream`, and `basic_ostringstream`.
- C++11 locale facet symbols for `collate`, `messages`, `numpunct`, `moneypunct`, `time_get`, `money_get`, and `money_put`, including by-name variants and explicit `has_facet`, `use_facet`, and `__try_use_facet` instantiations.
- Legacy pre-C++11 ABI stream, string, locale, facet, iostream, `strstream`, and operator overload symbols, preserving compatibility beside the newer `std::__cxx11` namespace exports.
- Runtime support APIs from libsupc++/CXXABI, including allocation/deallocation operators, exception runtime entry points such as `__cxa_throw`, guard functions, vector construction/destruction helpers, `__dynamic_cast`, `__gxx_personality_v0`, RTTI/typeinfo objects, VTTs, vtables, and typeinfo names.
- Library helper APIs for error throwing, red-black tree operations, stream insertion/extraction helpers, `to_chars`/`from_chars` floating conversions, category singletons, atomics, futures/threading support, and initialization helpers.

## Control Flow

The text file has no executable control flow. Its operational flow comes from downstream ABI comparison tooling: parse each record, classify it by row kind, symbol name, object size, and version tag, compare the produced libstdc++.so symbol table for this target against the baseline, and flag additions, removals, size changes, or version changes.

Within the chunk, function rows run from line 3514 through line 4642. Object and version-node rows begin at line 4643 and continue to EOF. This ordering is significant for stable generated diffs but should not be treated as semantic call order.

The visible function section follows broad library groups: final C++11 wide string members, C++11 locale and stringstream members, legacy stream and locale members, explicit template instantiations, memory allocation and CXXABI runtime functions. The object section then lists version nodes, booleans and integer constants, RTTI/typeinfo/vtables/VTTs, facet IDs, guard variables, and platform-sized data objects.

## State

The persistent state represented by this chunk is the expected exported ABI surface for `libstdc++-v3/config/abi/post/sparc64-linux-gnu/32`. Important visible state includes:

- Dual ABI coverage: both old `std::basic_string`/stream symbols and `std::__cxx11` symbols are present. This captures the libstdc++ dual ABI boundary introduced at `GLIBCXX_3.4.21`.
- Version evolution: `GLIBCXX_3.4` appears heavily for long-standing exports, `GLIBCXX_3.4.21` for C++11 ABI exports, `GLIBCXX_3.4.26` for filesystem/codecvt and default constructors, `GLIBCXX_3.4.29` for stringstream allocator/move string overloads and floating `to_chars`/`from_chars`, `GLIBCXX_3.4.31` for facet access helpers and extended floating conversions, and `GLIBCXX_3.4.35` for newer string/default-construction and syncbuf support.
- Target object sizes: object records include 1-byte `numeric_limits` flags and lock tag objects, 4-byte constants and facet IDs, 8-byte typeinfo pointers/guards/VTTs, 20-byte vtables on this 32-bit ABI, and larger typeinfo-name strings or vtables up to 1028 bytes.
- RTTI and exception state: the chunk exposes fundamental CXXABI typeinfo/typeinfo-name objects, exception category/typeinfo objects, vtables for standard exceptions, and future/thread/filesystem exception support.
- Locale state: locale category masks, facet IDs, facet guard variables, vtables, by-name facet typeinfo, and `moneypunct` static `intl` flags are exported for both narrow and wide character variants.

## Dependencies

This chunk depends on the libstdc++ ABI baseline generation format used by GCC's `make check-abi` flow and related scripts. Consumers need to understand Itanium C++ ABI mangling, ELF symbol versioning, and the 32-bit SPARC object-size expectations encoded in `OBJECT:<size>`.

The listed symbols depend semantically on several libstdc++ and libsupc++ subsystems:

- `std::__cxx11` dual ABI implementation for strings, string streams, and locale facets.
- iostream, locale, monetary/time formatting, codecvt, filesystem, future, thread, regex, and `charconv` library components.
- CXXABI runtime support for exceptions, RTTI, dynamic casting, array allocation helpers, guard variables, and personality routines.
- Target ABI rules for object sizes, vtable layout, typeinfo layout, thunks, and symbol version attachment.

The file does not include generation metadata or comments in this chunk; provenance such as compiler version, configure flags, and the ABI checker invocation must be resolved from surrounding repository scripts or earlier file/chunk context.

## Risks And Edge Cases

The chunk starts mid-family at `basic_string<wchar_t>::replace`, so any report or merger that treats this chunk as a complete family boundary will undercount the wide-string API. Earlier lines contain the preceding `std::__cxx11::basic_string` symbols.

Symbol versions are part of the API. Moving a symbol between `GLIBCXX_3.4`, `GLIBCXX_3.4.21`, newer `GLIBCXX_3.4.*`, or `CXXABI_*` nodes is an ABI change even when the mangled symbol text remains present.

Object size is target-specific and high risk on this 32-bit ABI. A size change for vtables, RTTI, facet IDs, `numeric_limits` constants, or typeinfo-name objects can indicate layout, configuration, or compiler emission drift. The many 1-byte and 4-byte constants are particularly easy to mishandle if a parser assumes object symbols have pointer-sized storage.

The zero-sized `OBJECT:0:` version-node rows are not real data symbols. Treating them as missing objects or stripping them during normalization would corrupt ABI version coverage.

Dual ABI symbols intentionally duplicate apparent functionality across `std::basic_string` and `std::__cxx11::basic_string`. Deduplicating by demangled base name, or comparing only demangled names without ABI tags, would hide real ABI requirements.

The CXXABI entries are intertwined with libstdc++ baseline checking even though many names begin with `__cxa` or relate to RTTI. A consumer scoped only to `std::` exports would miss required runtime symbols such as `__cxa_throw`, `__dynamic_cast`, allocation operators, and fundamental typeinfo objects.

## Unresolved Cross-Chunk References

Lines before 3514 contain the beginning of this same baseline file, including earlier `std::__cxx11::basic_string` members and preceding ABI families. They are needed to reconstruct complete per-class and per-component symbol coverage.

This chunk reaches EOF at line 6079, so there is no following same-file chunk. The unresolved references are backward only: whole-file synthesis must merge this report with earlier chunk reports for the first half of the baseline and must not infer full-file counts from the 2,566 records visible here alone.

The exact source of each symbol in libstdc++ implementation files is not visible from this generated baseline. Mapping rows back to implementation units requires cross-reference with libstdc++ sources, version scripts, and target build output outside this chunk.
