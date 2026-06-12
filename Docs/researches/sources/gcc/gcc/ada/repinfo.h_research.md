# Research: sources/gcc/gcc/ada/repinfo.h

## Purpose
`repinfo.h` is the C declaration companion to the Ada `Repinfo` package. It exposes the compact tree-expression encoding used when constructing representation information nodes.

## Important APIs/data structures
- `Node_Ref` and `Node_Ref_Or_Val` are unsigned scalar handles used to reference created nodes or literal values.
- `TCode` is the compact tree-code type.
- The `#define` block enumerates expression kinds such as `Plus_Expr`, `Exact_Div_Expr`, `Truth_And_Expr`, and `Dynamic_Val`.
- Exported constructor `Create_Node`, mapped to `repinfo__create_node`.

## Control flow
The header itself is declarative. Operationally, callers choose a `TCode` and up to three operands, then delegate actual node creation to Ada via `Create_Node`.

## Dependencies
- Relies on GNAT scalar type `Uint`.
- Must track `repinfo.ads` exactly because the numeric codes are part of the cross-language contract.

## Integration points
- Used by C code that needs to describe layout/representation expressions in the form expected by Ada-side repinfo processing.
- The symbolic codes mirror GCC tree operation categories but are curated for the Ada representation pipeline.

## Risks
- Numeric-code drift is the main risk; a reordered or mismatched constant table would silently build wrong expression trees.
- The interface is compact and untyped, so misuse of operands is easy for callers and hard to detect locally.

## Test/build signals
- Build signal is straightforward header compatibility.
- Runtime/functional signal is correct downstream interpretation of constructed nodes by Ada repinfo consumers.
