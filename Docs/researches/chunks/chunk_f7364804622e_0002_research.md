# Chunk Research: chunk_f7364804622e_0002

Source path: `sources/gcc/libstdc++-v3/config/abi/post/sparc-linux-gnu/baseline_symbols.txt`
Line range: 3904-3938

## Scope

This chunk is a narrow slice of the SPARC GNU/Linux libstdc++ post-baseline ABI symbol list. Every visible entry is an exported `OBJECT:8` data symbol, not executable code. The range covers:

- RTTI/typeinfo objects for selected libstdc++ classes and standard runtime classes.
- RTTI/typeinfo objects for fundamental C++ types.
- The first visible VTT objects for standard iostream classes.

The source file is an ABI baseline artifact: the line order, symbol names, object sizes, and symbol-version tags are the relevant data. This chunk does not define the implementation of any class or function.

## APIs And ABI Surface

The exported ABI surface in this chunk consists of 35 object symbols, each recorded with size `8` for this SPARC baseline.

Class and library typeinfo objects:

- `typeinfo for std::locale::facet` at `GLIBCXX_3.4`.
- `typeinfo for std::ctype_base`, `std::money_base`, `std::codecvt_base`, `std::messages_base`, `std::ios_base`, `std::exception`, `std::time_base`, and `std::type_info` at `GLIBCXX_3.4`.
- `typeinfo for std::error_category` at `GLIBCXX_3.4.11`.
- `typeinfo for std::basic_streambuf<char, std::char_traits<char> >` and the `wchar_t` specialization at `GLIBCXX_3.4`.
- `typeinfo for std::nested_exception` at `CXXABI_1.3.5`.

Fundamental-type typeinfo objects:

- `signed char`, `bool`, `char`, `double`, `long double`, `float`, `unsigned char`, `int`, `unsigned int`, `long`, `unsigned long`, `short`, `unsigned short`, `void`, `wchar_t`, `long long`, and `unsigned long long` at `CXXABI_1.3`.
- `__float128` is present as `_ZTIg` with version `CXXABI_LDBL_1.3`.

VTT objects:

- `VTT for std::basic_istream<char, std::char_traits<char> >` at `GLIBCXX_3.4`.
- `VTT for std::basic_ostream<char, std::char_traits<char> >` at `GLIBCXX_3.4`.
- `VTT for std::basic_istream<wchar_t, std::char_traits<wchar_t> >` at `GLIBCXX_3.4`.
- `VTT for std::basic_ostream<wchar_t, std::char_traits<wchar_t> >` at `GLIBCXX_3.4`.

These are data ABI entries used by compiled C++ programs for RTTI, exception handling, dynamic casts, type comparisons, locale/iostream runtime behavior, and virtual-base construction/destruction mechanics.

## Control Flow

There is no direct control flow in this chunk. It is consumed as baseline data by libstdc++ ABI tooling, which compares the shared library's exported dynamic symbols against this target-specific reference.

The relevant data-driven flow is:

1. The ABI checker reads or generates an observed symbol set for a SPARC GNU/Linux libstdc++ build.
2. It compares each observed symbol's kind, size, mangled name, and version against this `baseline_symbols.txt` file.
3. Entries in this chunk validate that the listed RTTI and VTT objects remain exported with the expected object size and symbol version.
4. A missing, resized, renamed, or re-versioned entry would be reported as an ABI compatibility change.

No runtime dispatch or executable behavior is encoded by these lines.

## State And Invariants

The state represented here is immutable ABI metadata:

- Every entry must remain an `OBJECT`, not a function symbol.
- Every entry has expected size `8`, matching this SPARC target's pointer-sized typeinfo/VTT object export representation in the baseline.
- Mangled names are Itanium C++ ABI names. The `_ZTI...` prefix denotes typeinfo objects, and `_ZTT...` denotes VTT objects.
- Symbol versions are part of the compatibility contract. Older runtime objects generally use `GLIBCXX_3.4` or `CXXABI_1.3`; later additions such as `std::error_category` and `std::nested_exception` use later version nodes.
- Fundamental-type typeinfo exports are tied to the C++ ABI runtime, while most standard-library class typeinfo exports are tied to libstdc++ `GLIBCXX_*` version nodes.

## Dependencies

This chunk depends on several external definitions and build artifacts that are not visible in the requested range:

- The target ABI configuration for `sparc-linux-gnu`, including object size expectations and symbol version maps.
- The libstdc++ and libsupc++ implementations that actually emit the typeinfo and VTT objects.
- The C++ ABI demangling and symbol-version conventions used by the ABI checker.
- Version scripts or compatibility sources that assign symbols to `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_LDBL_*` version nodes.
- Adjacent baseline chunks that contain preceding guard variables/future typeinfo and following VTT/vtable/name entries.

Runtime consumers indirectly depend on these symbols through compiler-generated references for RTTI, exception propagation, stream hierarchy construction, and virtual inheritance support.

## Risks

- ABI regression risk: removing or hiding any of these symbols can break already-linked C++ binaries that reference standard typeinfo or iostream construction tables.
- Version-node risk: moving a symbol from `GLIBCXX_3.4` or `CXXABI_1.3` to a later version would be incompatible for binaries requiring the older node.
- Target-size risk: the `OBJECT:8` size is target-specific. A representation or pointer-size change would need deliberate baseline handling rather than an accidental edit.
- Long-double/extended-float risk: `_ZTIg` uses `CXXABI_LDBL_1.3`, so it is likely tied to SPARC long-double or extended floating-point ABI handling; changes here need cross-target ABI review.
- Boundary interpretation risk: this chunk begins after earlier CXXABI/future typeinfo entries and ends before the rest of the VTT/VTable region, so local review cannot prove ordering or completeness for the larger symbol group.

## Unresolved Cross-Chunk References

- Lines before 3904 contain preceding typeinfo objects for decimal floating types, `std::nullptr_t`, `__cxxabiv1` exception internals, and `std::__future_base` internals; those are part of the same surrounding RTTI block but outside this chunk.
- Lines after 3938 likely continue the VTT/vtable/name-related ABI block; the complete iostream hierarchy surface must be checked in adjacent chunks.
- The actual class definitions for `std::locale::facet`, locale category bases, stream buffers, `std::ios_base`, `std::exception`, `std::nested_exception`, and `std::error_category` are outside this baseline file.
- The version scripts or generated symbol maps that assign these symbols to `GLIBCXX_*`, `CXXABI_*`, and `CXXABI_LDBL_*` nodes are not in this range.
- The ABI checker logic that interprets `OBJECT:8:` records is outside this file, so this chunk only documents the baseline data it consumes.
