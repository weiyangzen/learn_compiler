# Research: sources/gcc/gcc/m2/gm2-gcc/m2treelib.h

## Purpose
`m2treelib.h` declares the C/C++ helper surface for low-level gm2 tree construction utilities.

## Important APIs/data structures
- Declares all major helpers from `m2treelib.cc`, including:
  - bit-test jump builder
  - modify-expression builder
  - call builders with 0-3 fixed arities and list-based arity
  - set field/address/value helpers
  - `add_stmt`
  - `build_stmt`
  - `m2treelib_nCount`
- Uses a simplified `EXTERN` macro without `extern "C"` wrapping.

## Control flow
- No runtime logic lives in the header.
- It defines the utility surface used internally by C++ gm2 code.

## Dependencies
- Requires visible GCC `tree`, `location_t`, `enum tree_code`, and `bool`.
- Depends on `m2treelib.cc` implementation.

## Integration points
- Included by `m2statement.cc` and `m2type.cc` to build and manipulate low-level GCC trees.

## Risks
- The header exports `add_stmt` and `build_stmt`, which are very generic and easy to misuse outside the narrow conventions expected by gm2.
- Lack of explicit C linkage makes this header a C++-only practical surface despite the `.def` module exposing equivalent functionality cross-language.

## Test/build signals
- Build signal is successful linkage for declared helpers across gm2-gcc translation units.
