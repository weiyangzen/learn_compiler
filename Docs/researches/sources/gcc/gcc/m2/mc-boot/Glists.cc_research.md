# Research: sources/gcc/gcc/m2/mc-boot/Glists.cc

## Purpose

`Glists.cc` implements a small pointer-list container used by the bootstrap compiler runtime. It stores opaque addresses in chained fixed-size buckets, providing append, lookup, deduplication, iteration, removal, and shallow duplication operations without templates or C++ containers.

## Important APIs/data structures

- `struct lists__T1_r`
  - One bucket node containing `noOfelements`, a small fixed `elements` array, and `next`.
- `MaxnoOfelements`
  - Fixed bucket size of 5 pointers, so larger logical lists become linked chains of small arrays.
- Public APIs
  - `lists_initList`, `lists_killList`, `lists_putItemIntoList`, `lists_getItemFromList`, `lists_getIndexOfList`, `lists_noOfItemsInList`, `lists_includeItemIntoList`, `lists_removeItemFromList`, `lists_isItemInList`, `lists_foreachItemInListDo`, `lists_duplicateList`.
- Internal helper
  - `removeItem` compacts one bucket in place and frees it when it becomes empty and is not the head bucket.

## Control flow

1. `lists_initList` allocates an empty head bucket.
2. `lists_putItemIntoList` appends into the current bucket until it is full, then recurses into `next` or allocates a new bucket.
3. Query helpers walk the chain linearly:
   - `lists_getItemFromList` consumes `n` across bucket lengths.
   - `lists_getIndexOfList` recursively returns the first match index.
   - `lists_noOfItemsInList` totals all bucket counts.
4. `lists_includeItemIntoList` performs a containment check before appending.
5. `lists_removeItemFromList` searches for the target, compacts the bucket, and may free an emptied non-head bucket.
6. `lists_foreachItemInListDo` iterates by logical index instead of by bucket pointers, relying on `lists_getItemFromList`.
7. `lists_duplicateList` shallow-copies pointer values into a fresh list.

## Dependencies

- `GStorage.h`
  - Allocation and deallocation for bucket nodes.
- `GsymbolKey.h`
  - Provides the callback wrapper type used by `lists_foreachItemInListDo`.
- Standard bootstrap headers and `bool`.

## Integration points

- Any compiler subsystem needing a generic list of opaque pointers can use this container.
- The callback signature tied to `symbolKey_performOperation` suggests close use with declaration/symbol traversals.
- Because elements are raw `void *`, the container can hold AST nodes, symbol handles, or other runtime objects.

## Risks

- The container is shallow only; it never owns pointed-to elements.
- Indexing is 1-based in several APIs, which is easy to misuse from C/C++ call sites.
- `lists_isItemInList` assumes `l` is non-null and dereferences it immediately; callers must not pass `NULL`.
- Iteration via repeated `lists_getItemFromList` is O(n^2) in `lists_foreachItemInListDo` and `lists_duplicateList`, acceptable for tiny lists but not scalable.

## Test/build signals

- `_M2_lists_init` and `_M2_lists_fini` exist as generated module hooks but do no work, indicating this unit is expected to link into the generated runtime lifecycle.
- Runtime tests should cover bucket rollover, removing from head and non-head buckets, duplicate prevention, and shallow-copy semantics.
- Successful compiler builds using list-backed traversals are a strong practical signal because misuse would surface quickly as missing or duplicated nodes.
