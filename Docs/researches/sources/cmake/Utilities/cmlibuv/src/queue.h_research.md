# Research: sources/cmake/Utilities/cmlibuv/src/queue.h

## Purpose
This header implements libuv’s intrusive doubly-linked queue primitives. It is a foundational internal utility used by the event loop, threadpool, timer ready lists, async handle lists, and many pending-work queues.

## Important APIs/Data Structures
- `uv__queue_data(pointer, type, field)` recovers the containing struct from an embedded queue node.
- `uv__queue_foreach()` iterates from head to tail.
- Core operations: `uv__queue_init()`, `uv__queue_empty()`, `uv__queue_head()`, `uv__queue_next()`, `uv__queue_add()`, `uv__queue_split()`, `uv__queue_move()`, `uv__queue_insert_head()`, `uv__queue_insert_tail()`, and `uv__queue_remove()`.
- The queue node type itself is defined elsewhere in libuv headers; this file provides only the algorithms.

## Control Flow
- All operations mutate raw `next`/`prev` pointers in place.
- `uv__queue_move()` either reinitializes the destination if the source is empty or splits the full list into the destination sentinel.
- `uv__queue_add()` concatenates two circular lists by rewiring their tails.
- Removal is non-owning: nodes are detached but not reinitialized unless the caller does so explicitly.

## Dependencies
- Only `<stddef.h>` for `offsetof()`.
- Callers must provide a struct type that embeds a `struct uv__queue` field and preserve circular-list invariants.

## Integration Points
- `threadpool.c`, `timer.c`, `core.c`, and `async.c` all rely on these queue operations for pending and ready lists.
- Because the queue is intrusive, it integrates directly into libuv handle/request structs without extra allocation.

## Risks
- There is no runtime validation. Double-remove, missing init, or aliasing one node into multiple lists will corrupt global event-loop state quickly.
- `uv__queue_add()` and `uv__queue_split()` are compact but non-obvious; mistakes in future edits would break many subsystems at once.

## Test/Build Signals
- This is header-only infrastructure with no platform branches.
- Its heavy reuse means failures usually appear as secondary corruption in higher-level tests rather than isolated queue-specific compile errors.
