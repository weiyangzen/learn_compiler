# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_queue.c

## Purpose
This file implements a minimal singly linked FIFO queue for opaque pointers using raw heap allocation per node.

## Important APIs/Data Structures
- Queue lifecycle and operations:
  - `nghttp2_queue_init`
  - `nghttp2_queue_free`
  - `nghttp2_queue_push`
  - `nghttp2_queue_pop`
  - `nghttp2_queue_front`
  - `nghttp2_queue_back`
  - `nghttp2_queue_empty`
- Uses `nghttp2_queue_cell` nodes and `nghttp2_queue` front/back pointers.

## Control Flow
- `init` sets both ends to `NULL`.
- `push` allocates a new cell with `malloc`, appends it to `back` if present, otherwise initializes both `front` and `back`, and returns `NGHTTP2_ERR_NOMEM` on allocation failure.
- `pop` asserts the queue is non-empty, unlinks the front node, clears `back` when removing the last node, and frees the node.
- `front` and `back` assert non-empty queue and return the stored opaque payload.
- `free` walks the list and frees all remaining cells but intentionally does not free payload pointers.

## Dependencies
- Includes `nghttp2_queue.h`, `<string.h>`, and `<assert.h>`.
- Uses raw `malloc`/`free` rather than `nghttp2_mem`.

## Integration Points
- Suitable for simple internal worklists where per-node allocation cost is acceptable and values are externally owned.
- Semantics match a plain FIFO, making it distinct from `nghttp2_outbound_queue` which uses intrusive links inside items.

## Risks
- `front`, `back`, and `pop` require non-empty queues and enforce that only with assertions; release builds may rely on caller discipline.
- Because it uses raw libc allocation, it bypasses nghttp2's custom allocator path.
- The unused `<string.h>` include suggests the file is simpler than its includes imply but otherwise is harmless.

## Test/Build Signals
- Basic build coverage is enough for signatures.
- Runtime tests should cover empty/non-empty transitions, multi-element push/pop order, and correct behavior after `free`.
