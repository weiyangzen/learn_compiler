# Research: sources/gcc/gcc/m2/pge-boot/GSymbolKey.h

## Purpose
This header declares the symbol-table abstraction used to map `NameKey_Name` values to compiler or lexer symbol IDs. It presents the tree as an opaque handle rather than exposing node layout.

## Important APIs/Data Structures
`SymbolKey_SymbolTree` is an opaque `void *` handle, `SymbolKey_NulKey` is defined as `0`, and two callback wrapper structs model predicate and action procedures over symbol IDs. The exported operations include tree lifecycle, lookup, insert/delete, containment checks, traversal, and conditional counting.

## Control Flow
The API suggests a classic mutable map lifecycle: initialize a tree, mutate or inspect it, optionally traverse it with callbacks, then destroy it. Condition-bearing operations such as `DoesTreeContainAny` and `ForeachNodeConditionDo` rely on caller-supplied procedure wrappers.

## Dependencies
The header includes `GSYSTEM.h` and `GNameKey.h` in addition to `stdbool.h`. Those dependencies define the shared runtime conventions and the key type being indexed.

## Integration Points
The lexer in `Gbnflex.cc` is a direct consumer, using this API to populate and query reserved-word tokens. The opaque-handle design allows callers to compile without depending on the actual BST node representation.

## Risks
The header hides the sentinel-root convention and traversal order used by the implementation, so consumers cannot infer those details from the declarations alone. Because callbacks operate on raw unsigned symbol IDs, misuse is easy if a caller assumes richer type safety.

## Test/Build Signals
ABI stability of the callback wrapper structs is important because generated Modula-2 code will pass them by value. Runtime tests should verify that callback-based queries and traversals remain compatible with the implementation.
