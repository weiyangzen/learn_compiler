# Research: sources/gcc/gcc/m2/gm2-compiler/Lists.def

## Purpose
This module provides a generic unordered list abstraction over `WORD` values. It is a foundational container interface for compiler services that need lightweight collections without committing to an exported representation.

## Important APIs/Data Structures
`List` is opaque. The exported API covers lifecycle (`InitList`, `KillList`), insertion and retrieval (`PutItemIntoList`, `GetItemFromList`, `GetIndexOfList`, `NoOfItemsInList`), set-like helpers (`IncludeItemIntoList`, `RemoveItemFromList`, `IsItemInList`), iteration (`ForeachItemInListDo`), and cloning (`DuplicateList`). Iteration uses the imported callback type `SymbolKey.PerformOperation`.

## Control Flow
Typical use is to initialize a list, populate it with symbol IDs or similar `WORD` values, optionally prevent duplicates through `IncludeItemIntoList`, iterate using `ForeachItemInListDo`, and finally destroy or duplicate the structure as needed. The module clearly supports both bag-like and set-like usage depending on which insertion routine callers choose.

## Dependencies
It imports `SYSTEM.WORD` for element representation and `SymbolKey.PerformOperation` for callback traversal.

## Integration Points
This is a general utility that can back dependency graphs, watch lists, case-range collections, or module ordering structures. The callback-based traversal is particularly useful for pass code that wants to apply existing symbol-table operations.

## Risks
The list is described as unordered, so callers must not infer stable ordering from numeric indices unless the implementation documents more. `RemoveItemFromList` assumes only one occurrence, which creates a mismatch risk if callers used raw `PutItemIntoList` to allow duplicates.

## Test/Build Signals
Key signals are duplicate-handling behavior, iteration visiting all items exactly once, and `DuplicateList` producing an independent copy. Interface mismatches will appear quickly because the container is used via opaque handles and callback signatures.
