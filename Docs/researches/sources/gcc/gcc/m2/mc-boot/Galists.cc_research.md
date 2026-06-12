# Research: sources/gcc/gcc/m2/mc-boot/Galists.cc

## Purpose
This generated implementation provides a small address-list container for the GNU Modula-2 runtime. It stores `void *` entries in fixed-size chunks linked into a simple chain and supports insertion, lookup, removal, traversal, duplication, and equality checks.

## Important APIs/Data Structures
The core private structure is `alists__T1_r`, which stores `noOfelements`, an inline array of `MaxnoOfelements` addresses, and a `next` pointer. `alists_alist` is exposed as an opaque `void *`. Public APIs include `alists_initList`, `killList`, `putItemIntoList`, `getItemFromList`, `getIndexOfList`, `noOfItemsInList`, `includeItemIntoList`, `removeItemFromList`, `isItemInList`, `foreachItemInListDo`, `duplicateList`, and `equalList`. The private helper `removeItem` shifts array contents left and may unlink and deallocate an empty non-head chunk.

## Control Flow
Creation allocates one empty chunk via `Storage_ALLOCATE`. Appends fill the current chunk until `MaxnoOfelements` is reached, then recurse into `next` or allocate a new chunk. Indexed lookup walks the chain subtracting each chunk's local count until the target falls inside one chunk. Removal linearly scans chunks and local slots, then calls `removeItem` to compact storage. Traversal helpers such as `foreachItemInListDo`, `duplicateList`, and `equalList` repeatedly call `noOfItemsInList` and `getItemFromList`, making them conceptually simple but not especially efficient.

## Dependencies
The file depends on `GStorage.h` for allocation and deallocation and on `GSYSTEM.h` through the public header. It also uses the standard generated runtime scaffold from `config.h` and `system.h`.

## Integration Points
This container is suitable for runtime subsystems that need a lightweight list of opaque addresses without exposing element types. The public ABI is declared in `Galists.h`, and lifecycle hooks `_M2_alists_init/_fini` fit the normal `mc-boot` module pattern.

## Risks
Several behavioral edges stand out. `alists_isItemInList` dereferences `l` immediately and will crash if called with `NULL`. `alists_getIndexOfList` returns `0` only when the initial list pointer is null; for a non-null list where the item is absent, the recursive addition causes it to return the total element count, which is ambiguous with a valid final index. `equalList` checks cardinality plus membership but ignores order and duplicate multiplicity, so two different multisets can compare equal. `foreachItemInListDo` and `duplicateList` are effectively quadratic because each indexed access rescans the list.

## Test/Build Signals
The generated banner identifies `alists.mod` as the source of truth. The implementation is fully self-contained in this file, with no assertions or explicit debug tracing, so regression tests would need to exercise null handling, duplicate entries, removals across chunk boundaries, and the ambiguous not-found index behavior.
