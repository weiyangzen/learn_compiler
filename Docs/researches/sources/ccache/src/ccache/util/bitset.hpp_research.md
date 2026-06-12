# Research: sources/ccache/src/ccache/util/bitset.hpp

## Purpose
Defines a small typed bitset wrapper for enum-like flag values.

## Important APIs/data structures
The main template is `util::BitSet<T>`, with methods `contains`, `empty`, `clear`, `insert`, `erase`, `from_bitmask`, and `to_bitmask`. Storage is a single `std::underlying_type_t<T>` value.

## Control flow
All operations are inline and perform direct bitwise manipulation on the underlying integral mask. `from_bitmask` bridges from raw masks back into the typed wrapper.

## Dependencies
Depends only on `<type_traits>`.

## Integration points
Useful anywhere ccache wants enum-typed flag sets without pulling in `std::bitset` or losing type information to plain integers.

## Risks
The template assumes `T`’s values are already proper bit flags; it does not validate that at compile time. Misusing sequential enums would produce incorrect set behavior.

## Test/build signals
Its tiny inline-only design suggests low overhead and broad reuse potential. Correctness mostly depends on caller discipline and enum definitions.
