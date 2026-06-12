# Research: sources/gcc/gcc/m2/gm2-gcc/m2tree.def

## Purpose
`m2tree.def` is the Modula-2 definition module for the small tree-query utility layer implemented in `m2tree.cc`.

## Important APIs/data structures
- Imports `tree` and `ADDRESS`.
- Exposes:
  - `IsAConstant`
  - `IsOrdinal`
  - `IstreeOverflow`
  - `skip_const_decl`
  - `skip_type_decl`
  - `is_type`
  - `is_array`
  - `is_var`
  - `debug_tree`
- The interface is utility-oriented and intentionally stateless.

## Control flow
- No logic exists here.
- It defines the Modula-2-facing classification and normalization surface for GCC trees.

## Dependencies
- Depends on the corresponding C/C++ implementation.
- `IstreeOverflow` is declared here, but this subset’s `m2tree.cc` does not implement `m2tree_IsTreeOverflow`; that mismatch is notable.

## Integration points
- Lets Modula-2 code use the same tree-classification helpers as the C++ frontend helpers.

## Risks
- The apparent `IstreeOverflow` interface/implementation mismatch is the main risk visible in this subset.
- Naming style differs from the C side (`skip_type_decl` vs `m2tree_skip_type_decl`), so binding generation must map correctly.

## Test/build signals
- Build signal is successful foreign binding generation and linkage.
- A linkage failure around `IstreeOverflow` would be an important build-time signal if this interface is exercised.
