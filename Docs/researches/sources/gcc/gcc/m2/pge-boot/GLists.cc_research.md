# Research: sources/gcc/gcc/m2/pge-boot/GLists.cc

## Purpose
`GLists.cc` implements an unordered list of `unsigned int` values for the generated GNU Modula-2 runtime. The representation is a linked chain of fixed-capacity nodes, which keeps the implementation simple and avoids reallocating one contiguous array as the list grows.

## Important APIs/Data Structures
- Public lifecycle APIs: `Lists_InitList`, `Lists_KillList`, `Lists_DuplicateList`.
- Public element operations: `Lists_PutItemIntoList`, `Lists_GetItemFromList`, `Lists_GetIndexOfList`, `Lists_NoOfItemsInList`, `Lists_IncludeItemIntoList`, `Lists_RemoveItemFromList`, `Lists_IsItemInList`, `Lists_ForeachItemInListDo`.
- Private helper `RemoveItem` compacts a node after deletion and unlinks/deallocates an empty non-head node.
- Internal representation:
  - `Lists_list` stores `NoOfElements`, an inline `Elements` array of size `MaxNoOfElements` (5), and `Next`.
  - `Lists_List` is an opaque `void *` publicly but is a `Lists_list *` internally.
- Callback iteration uses `SymbolKey_PerformOperation`, imported from the header.

## Control Flow
- `Lists_InitList` allocates one empty node. `KillList` recursively frees the chain from head to tail.
- `Lists_PutItemIntoList` appends into the first node with free capacity; if the current node is full, it recurses into `Next` or allocates a new tail node.
- `Lists_GetItemFromList` iteratively walks node lengths until the requested 1-based position falls inside one node.
- `Lists_GetIndexOfList` recursively searches nodes and returns the first matching 1-based index, offset by the size of earlier nodes.
- `Lists_NoOfItemsInList` iteratively sums `NoOfElements` across the chain.
- `Lists_IncludeItemIntoList` performs a membership check first, then appends only if absent.
- `Lists_RemoveItemFromList` searches nodes for the target value, then delegates to `RemoveItem`, which shifts in-node elements left and removes an empty non-head node from the chain.
- `Lists_ForeachItemInListDo` first computes total length and then repeatedly calls `Lists_GetItemFromList`, so iteration is intentionally simple rather than asymptotically efficient.
- Module init/fini hooks are present but empty.

## Dependencies
- The implementation includes `GLists.h` and `GStorage.h`.
- Node allocation and deallocation rely on `Storage_ALLOCATE` and `Storage_DEALLOCATE`.
- No string/runtime helper modules are involved beyond the generated type wrappers.

## Integration Points
- `GLists.h` is the paired public interface.
- The callback type comes from `GSymbolKey.h` through the header, which indicates this list is intended for use in symbol-processing code elsewhere in the larger project.
- Because stored payloads are plain `unsigned int`, the module integrates as a lightweight container for ids, keys, or indexes rather than arbitrary pointers.

## Risks
- `Lists_IsItemInList` assumes `l` is non-null and immediately dereferences it inside a `do` loop. Callers must not pass `NULL`.
- `Lists_GetIndexOfList` returns `0` when the value is absent, but indices are 1-based, so callers need to treat zero as sentinel explicitly.
- `Lists_ForeachItemInListDo` is O(n^2) because it recomputes each item through indexed lookup after computing total length.
- `RemoveItem` only deallocates empty nodes when there is a previous node; an empty head node remains allocated, which is fine for a container sentinel but means “empty list” and `NULL` are different states.

## Test/Build Signals
- The file is generated from `Lists.mod`, so changes are expected to come from the Modula-2 source generator path.
- Empty `_M2_Lists_init` / `_M2_Lists_fini` hooks show the module participates in the standard runtime ABI even without startup logic.
- The tiny fixed node capacity (`MaxNoOfElements = 5`) is a design signal that this structure favors generator simplicity and low per-node complexity over high-performance iteration.
