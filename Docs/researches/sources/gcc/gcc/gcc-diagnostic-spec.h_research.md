# Research: sources/gcc/gcc/gcc-diagnostic-spec.h

## Purpose
`gcc-diagnostic-spec.h` declares the language-independent warning-suppression bitset and map types used to attach per-location warning disposition metadata inside GCC.

## Important APIs/data structures
- `class nowarn_spec_t` wraps an `unsigned m_bits` bitset with semantic flags for warning groups: `NW_ACCESS`, `NW_LEXICAL`, `NW_NONNULL`, `NW_UNINIT`, `NW_VFLOW`, `NW_DANGLING`, `NW_REDUNDANT`, `NW_OTHER`, and aggregate `NW_ALL`.
- Constructors and helpers include the default constructor, `nowarn_spec_t(opt_code)`, and `from_bits(unsigned)`.
- Operator overloads expose raw-bit conversion, emptiness check (`operator!`), bitwise inversion, in-place `|=`, `&=`, `^=`, and free `operator|`, `operator&`, `operator==`, `operator!=`.
- `typedef hash_map<location_hash, nowarn_spec_t> nowarn_map_t;` defines the storage type, and `extern GTY(()) nowarn_map_t *nowarn_map;` exposes the global map.

## Control flow
- This header is declarative rather than algorithmic. Its core control semantics are encoded in the bitwise operators: callers construct a spec from an `opt_code`, combine/mask it, and store the resulting bitset in `nowarn_map`.
- `operator~` intentionally masks against `NW_ALL`, preventing callers from propagating bits outside the declared warning groups.

## Dependencies
- Includes `hash-map.h` and relies on GCC types such as `opt_code`, `location_hash`, `location_t`, and GTY annotations from previously included core headers.

## Integration points
- Included by `gcc-diagnostic-spec.cc` for implementation and by any GCC subsystem that needs to query or update per-location warning suppression.
- The `opt_code` constructor ties this header to GCC’s generated option enums and warning taxonomy.
- The exported `nowarn_map` global forms a shared interface boundary for warning suppression state.

## Risks
- The header assumes upstream inclusion of core GCC type definitions; using it in the wrong include context would fail to compile.
- Extending warning suppression semantics requires coordinated updates to both the enum bit definitions here and the option mapping logic in the `.cc` file.
- Because `operator unsigned()` exposes the raw representation, callers can bypass abstraction and persist bit patterns that are only partially constrained by `NW_ALL`.

## Test/build signals
- Build health is mostly structural: this header must compile anywhere the suppression API is used, and the bitwise operators must remain compatible with `gcc-diagnostic-spec.cc`.
- There are no embedded tests, but compiler tests that depend on warning suppression exercise the API transitively.
