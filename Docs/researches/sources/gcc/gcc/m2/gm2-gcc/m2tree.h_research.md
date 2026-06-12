# Research: sources/gcc/gcc/m2/gm2-gcc/m2tree.h

## Purpose
`m2tree.h` declares the C/C++ utility helpers for GCC tree inspection and normalization.

## Important APIs/data structures
- Declares the same predicates and normalizers implemented in `m2tree.cc`.
- Includes `input.h` and `<stdbool.h>`.
- Defines fallback macro `SET_WORD_SIZE` as `INT_TYPE_SIZE` if not already present.

## Control flow
- No executable logic is present.
- It exposes a thin wrapper layer that other gm2-gcc modules use to avoid duplicating tree-code checks.

## Dependencies
- Depends on visible `tree` declarations and GCC input/location headers.
- Depends on `m2tree.cc` implementation.

## Integration points
- Included by multiple major gm2-gcc modules, especially `m2type`, `m2statement`, `m2treelib`, and `m2pp`.

## Risks
- The declared `m2tree_IsTreeOverflow` does not appear in the visible `m2tree.cc`, which suggests either another implementation source or an interface drift.
- `SET_WORD_SIZE` is labeled a “gross hack,” so downstream reliance on it is a maintenance risk.

## Test/build signals
- Build signal is header inclusion and linker completeness for all declared helpers.
