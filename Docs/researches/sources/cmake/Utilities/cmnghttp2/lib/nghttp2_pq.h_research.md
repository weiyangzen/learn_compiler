# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_pq.h

## Purpose
This header defines nghttp2's internal binary-heap priority queue interface and the small embedded entry record items must carry to support indexed removal.

## Important APIs/Data Structures
- `nghttp2_pq_entry` contains just `size_t index`.
- `nghttp2_pq` stores the heap array, allocator, current length, capacity, and comparator.
- Declares queue lifecycle, heap operations, iteration/update helpers, and callback type `nghttp2_pq_item_cb`.

## Control Flow
- No runtime logic is in the header, but the layout reveals the expected usage pattern:
  - each client object embeds `nghttp2_pq_entry`,
  - `less` defines the heap priority,
  - callbacks can inspect or update items through the generic entry pointer.

## Dependencies
- Includes public `nghttp2/nghttp2.h`, internal `nghttp2_int.h` for `nghttp2_less`, and `nghttp2_mem.h`.

## Integration Points
- Any scheduler or ordered worklist in nghttp2 can use this queue by embedding `nghttp2_pq_entry` and providing a comparator.
- The API surface supports both direct heap operations and bulk-update scenarios where priorities change in place.

## Risks
- The generic callback and comparator signatures rely on disciplined casting by callers.
- Exposed struct fields make it possible for internal code to mutate heap state incorrectly outside the implementation.
- Indexed removal means stale `index` values are logically part of the object contract.

## Test/Build Signals
- This header is likely included by scheduling code; compile errors should catch most signature changes.
- Behavioral testing belongs to the `.c` implementation and its callers' scheduling invariants.
