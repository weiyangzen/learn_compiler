# Research: sources/gcc/gcc/ada/atree.h

## Purpose

`atree.h` is the hand-maintained C header mirror of GNAT's Ada `Atree` package interface for read-only tree access. It lets C-side tree transformers or helpers inspect Ada syntax/semantic tree nodes without modifying the underlying tree.

## Important APIs/data structures

- Renamed exported functions:
  - `Parent` mapped to `atree__node_parent`
  - `Original_Node` mapped to `atree__original_node`
- Type alias:
  - `typedef Int Tree_Id;`
- Inline predicates:
  - `INLINE Boolean No (Tree_Id);`
  - `INLINE Boolean Present (Tree_Id);`
- Global:
  - `Current_Error_Node` mapped to `atree__current_error_node`

The comments clarify that `Tree_Id` is used as a union type covering `Node_Id`, `List_Id`, and `Elist_Id`.

## Control flow

This header only contains trivial inline logic:

- `No(N)` returns whether `N == Empty`.
- `Present(N)` returns the negation of `No(N)`.

Everything else is a declaration bridge to Ada-implemented functionality.

## Dependencies

- Relies on types and macros such as `Node_Id`, `Int`, `Boolean`, `INLINE`, and `Empty` being defined before inclusion, likely from the broader GNAT C interface headers.
- Must stay synchronized manually with `atree.ads` and `atree.adb`, as the comment explicitly warns.

## Integration points

- Bridges C code to Ada tree access routines by using Ada-generated symbol names like `atree__node_parent`.
- Intended for "tree transformer" style components that need to read the GNAT tree while respecting the design rule that the transformer must not mutate it.
- `Current_Error_Node` exposes shared compiler state into C consumers.

## Risks

- The file is manually synchronized with Ada sources, so interface drift is a real maintenance hazard.
- The `No`/`Present` predicates depend on the invariant that `Empty = No_List = 0`; if Ada-side representations change, the C inline logic becomes wrong immediately.
- Because it only exposes read operations, any C consumer that needs mutation must go elsewhere, which can tempt out-of-contract access patterns.

## Test/build signals

- Successful compilation of C users is an ABI consistency signal that required GNAT scalar types/macros remain compatible.
- The synchronization warning in the comment is the main maintenance/test signal.
- No standalone tests or diagnostics are provided in the header itself.
