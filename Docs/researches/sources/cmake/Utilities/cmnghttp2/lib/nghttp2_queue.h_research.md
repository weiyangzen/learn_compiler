# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_queue.h

## Purpose
This header defines a tiny opaque-pointer FIFO queue type and its procedural interface.

## Important APIs/Data Structures
- `nghttp2_queue_cell`: singly linked node with `data` and `next`.
- `nghttp2_queue`: holds `front` and `back` pointers.
- Declares init, free, push, pop, front, back, and empty-check operations.

## Control Flow
- The header itself has no behavior, but the exposed node layout shows this queue is non-intrusive and allocates one node per pushed element.

## Dependencies
- Includes public `nghttp2/nghttp2.h`.
- Uses `config.h` via quotes instead of angle brackets, matching older local-header style in this file.

## Integration Points
- Internal code can store arbitrary payload pointers without embedding queue links into the payload objects.
- The queue implementation is simpler but less allocator-flexible than intrusive queues used elsewhere.

## Risks
- Exposed node definitions mean callers could manipulate the linked list directly and violate queue invariants.
- No allocator abstraction is present, so users should not expect session-level custom memory behavior.

## Test/Build Signals
- Header misuse will usually be caught by the queue implementation or direct callers at compile time.
- Behavioral coverage depends on the `.c` implementation tests.
