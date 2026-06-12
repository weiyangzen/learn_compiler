# Research: sources/gcc/gcc/ada/nlists.h

## Purpose
`nlists.h` is the C-side mirror of GNAT's Ada `Nlists` package. It provides read-only accessors over Ada parse-tree list structures for consumers like GIGI and other back-end code.

## Important APIs/data structures
- `struct List_Header` stores `first`, `last`, and `parent` node IDs for a list.
- Global pointers `List_Headers_Ptr`, `Next_Node_Ptr`, and `Prev_Node_Ptr` expose Ada-owned tables.
- Inline traversal helpers `First`, `Last`, `Next`, `Prev`, and `Is_Empty_List`.
- External filtering helpers `First_Non_Pragma`, `Next_Non_Pragma`, and `Prev_Non_Pragma`.

## Control flow
The header is almost entirely inline index arithmetic. Each accessor translates a `List_Id` or `Node_Id` into an offset from `First_List_Id` or `First_Node_Id` and reads the corresponding table entry. There is no mutation support by design.

## Dependencies
- Requires GNAT compiler scalar types such as `Node_Id`, `List_Id`, and `Boolean`.
- Must remain synchronized with `nlists.ads` and `nlists.adb`.

## Integration points
- Consumed by tree readers and code generators that need fast list navigation in C.
- Depends on Ada code to allocate/populate the tables before C consumers run.

## Risks
- Like `namet.h`, ABI drift against the Ada package is the primary risk.
- The file intentionally omits mutators; code that assumes it can transform trees from C would violate the documented contract.
- There is a duplicated `First_Non_Pragma` macro/prototype block, which is harmless if consistent but easy to mishandle during maintenance.

## Test/build signals
- Build signal is clean inclusion in back-end code.
- Runtime signal is correct AST traversal in compiler passes that use these inline helpers.
