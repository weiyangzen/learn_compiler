# Research: sources/gcc/gcc/d/dmd/arraytypes.h

## Purpose
This header centralizes typedef aliases for the array container types used across the DMD AST and semantic code. It reduces template noise by assigning stable names to `Array<T*>` specializations and a few struct-valued arrays.

## Important APIs/data structures
- Typedefs such as `Expressions`, `Statements`, `Dsymbols`, `FuncDeclarations`, `Parameters`, `Identifiers`, `Modules`, and many others.
- Uses `Array<T>` from `root/array.h` and `BitArray` from `root/bitarray.h`.

## Control flow
There is no runtime logic. The file establishes common collection type names that other AST headers can share without circularly redefining them.

## Dependencies
- `root/array.h`
- `root/bitarray.h`
- Forward-declared AST classes and small structs referenced by the typedefs.

## Integration points
- Included by foundational AST headers such as `dsymbol.h` and `expression.h`.
- Shared typedef names make cross-header field declarations consistent.

## Risks
- Because the typedefs are pervasive, changing a name or element type would ripple across nearly all DMD AST code.
- The file relies on forward declarations being compatible everywhere it is included.

## Test/build signals
- Successful compilation of dependent AST headers is the direct signal.
- Breakage appears as type mismatches, missing declarations, or include-cycle fallout across semantic/codegen files.
