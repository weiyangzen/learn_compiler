# Research: sources/gcc/gcc/d/d-tree.def

## Purpose
This file declares the extra GCC tree codes that only the D front end needs. These codes represent operations or metadata that do not map cleanly onto standard GCC tree nodes.

## Important APIs/data structures
- `UNSIGNED_RSHIFT_EXPR`: logical right shift preserving unsigned semantics.
- `FLOAT_MOD_EXPR`: floating-point modulus lowered to `fmod`.
- `FUNCFRAME_INFO`: exceptional tree node used to carry closure/frame metadata.
- `DEFTREECODE(...)`: GCC macro used to register tree codes.

## Control flow
There is no runtime logic. The file is consumed by GCC tree-code generation machinery at build time so the D front end can construct and recognize these node kinds later.

## Dependencies
- GCC tree-code registration infrastructure.
- Consumers in D codegen, gimplification, and closure support that recognize these extra codes.

## Integration points
- `FLOAT_MOD_EXPR` aligns with codegen paths that lower D floating `%`.
- `FUNCFRAME_INFO` connects directly to closure/frame handling described in `d-tree.h` and used from `decl.cc`.
- `UNSIGNED_RSHIFT_EXPR` supports D semantics that differ from plain signed shifts.

## Risks
- Tree code order and registration must stay synchronized with GCC internals; mismatches can corrupt front-end/back-end interpretation.
- Adding or reusing codes incorrectly would be hard to diagnose because failures appear far from the declaration site.

## Test/build signals
- Successful tree-code table generation during build is the direct signal.
- Runtime signals include correct lowering of float modulus, logical shifts, and nested-function frame handling.
