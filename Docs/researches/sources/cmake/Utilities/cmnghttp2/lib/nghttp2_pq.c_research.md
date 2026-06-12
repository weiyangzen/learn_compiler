# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_pq.c

## Purpose
This file implements an allocator-aware binary heap priority queue for pointers to `nghttp2_pq_entry` objects, with support for insertion, top/pop, arbitrary removal, full-queue updates, and iteration.

## Important APIs/Data Structures
- Queue lifecycle: `nghttp2_pq_init`, `nghttp2_pq_free`.
- Heap operations: `nghttp2_pq_push`, `nghttp2_pq_top`, `nghttp2_pq_pop`, `nghttp2_pq_remove`.
- Utility operations: `nghttp2_pq_empty`, `nghttp2_pq_size`, `nghttp2_pq_update`, `nghttp2_pq_each`.
- Internal helpers: `swap`, `bubble_up`, `bubble_down`.
- Each queued item embeds `nghttp2_pq_entry.index`, allowing O(log n) removal without search.

## Control Flow
- `nghttp2_pq_push` grows capacity geometrically using `nghttp2_mem_realloc`, inserts at the end, records the index, then restores heap order with `bubble_up`.
- `nghttp2_pq_top` returns `NULL` for empty queues and the root element otherwise.
- `nghttp2_pq_pop` replaces the root with the last element, decrements length, fixes that item's index, and `bubble_down`s.
- `nghttp2_pq_remove` handles three cases:
  - removing the root delegates to `pop`,
  - removing the last element only shrinks length,
  - removing a middle element swaps in the last element, then chooses `bubble_down` or `bubble_up` based on comparator direction.
- `nghttp2_pq_update` runs a callback across all items, ORs together whether any ordering key changed, and if so rebuilds heap order by calling `bubble_down` from the back toward the root.
- `nghttp2_pq_each` walks items without permitting ordering changes and short-circuits on the first nonzero callback result.

## Dependencies
- Includes `nghttp2_pq.h`, `<stdio.h>`, `<assert.h>`, and `nghttp2_helper.h`.
- Uses typed max helper `nghttp2_max_size` and allocator wrappers from `nghttp2_mem`.
- Comparator semantics come from the caller-provided `nghttp2_less`.

## Integration Points
- Scheduling code can embed `nghttp2_pq_entry` in larger structs and rely on `index` for direct removal or updates.
- The queue is generic over item type as long as the first-class pointer can be cast back from `nghttp2_pq_entry *`.
- `nghttp2_pq_update` is useful when external state changes multiple priorities at once.

## Risks
- The heap assumes the comparator defines a strict and stable ordering; inconsistent comparators can corrupt heap behavior.
- `nghttp2_pq_remove` relies on the stored `index` being current. External mutation of `index` would be catastrophic.
- The implementation does not shrink capacity, so bursty workloads can retain large allocations.
- The include of `<stdio.h>` is unused in this file, which is harmless but suggests historical debug code.

## Test/Build Signals
- Compile-time validation is straightforward because the API and struct usage are explicit.
- High-value tests cover push/pop ordering, arbitrary remove from each position, update-triggered reheapification, and callback short-circuit behavior.
