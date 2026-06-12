# Research: sources/gcc/gcc/m2/mc-boot/Glists.h

## Purpose

`Glists.h` declares the public interface to the bootstrap compiler's generic pointer-list container. It exposes a minimal opaque list type and basic list-manipulation operations for generated code that needs unordered collections without depending on STL or handwritten typed containers.

## Important APIs/data structures

- `typedef void *lists_list`
  - Opaque handle for the list implementation.
- Constructors/destructors
  - `lists_initList`, `lists_killList`.
- Mutation/query APIs
  - `lists_putItemIntoList`, `lists_getItemFromList`, `lists_getIndexOfList`, `lists_noOfItemsInList`, `lists_includeItemIntoList`, `lists_removeItemFromList`, `lists_isItemInList`, `lists_duplicateList`.
- Traversal API
  - `lists_foreachItemInListDo(lists_list l, symbolKey_performOperation p)`.

## Control flow

Callers are expected to:

1. Allocate a list with `lists_initList`.
2. Append or include items through the mutation functions.
3. Query by position or membership as needed.
4. Optionally iterate with `lists_foreachItemInListDo`.
5. Release the entire structure with `lists_killList`.

The interface is intentionally simple and pointer-oriented, leaving element typing and ownership to callers.

## Dependencies

- `GSYSTEM.h`
- `GsymbolKey.h`
  - Needed for the traversal callback type.
- `config.h`, `system.h`, `<stdbool.h>`

## Integration points

- Used wherever compiler/runtime code needs a generic collection of `void *` items.
- The callback signature suggests common use with symbol or declaration walkers rather than arbitrary container consumers.

## Risks

- The opaque API does not document indexing conventions or nullability expectations; callers must know those from the implementation or convention.
- Since elements are raw addresses, there is no type safety and no element-lifetime management.
- `lists_killList` destroys only the container nodes, not the contents.

## Test/build signals

- Compilation confirms the shared callback wrapper and opaque handle contract stay stable.
- Link-time success requires the implementation in `Glists.cc`.
- Runtime tests should verify append/get/remove semantics and confirm duplicate suppression only applies when callers choose `lists_includeItemIntoList`.
