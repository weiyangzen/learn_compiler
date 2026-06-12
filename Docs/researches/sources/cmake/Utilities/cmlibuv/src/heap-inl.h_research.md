# Research: sources/cmake/Utilities/cmlibuv/src/heap-inl.h

## Purpose
This header implements a small binary min-heap used by libuv internals. It is header-only so subsystems such as timers can inline heap operations without adding another compilation unit.

## Important APIs/Data Structures
- `struct heap_node` stores `left`, `right`, and `parent` pointers for intrusive heap membership.
- `struct heap` stores the root pointer `min` and element count `nelts`.
- `heap_compare_fn` is the caller-supplied strict ordering callback.
- Exported operations: `heap_init()`, `heap_min()`, `heap_insert()`, `heap_remove()`, and `heap_dequeue()`.
- Internal helper `heap_node_swap()` swaps parent/child positions while preserving tree shape and parent links.

## Control Flow
- `heap_insert()` computes the insertion path from `nelts + 1`, walks the tree to the left-most free slot of the bottom row, inserts the node, then bubbles it upward while the compare function says it should precede its parent.
- `heap_remove()` locates the last node by reconstructing the path from `nelts`, unlinks it, splices it into the removed node’s position, then first bubbles down toward the smallest child and finally bubbles up if needed.
- `heap_dequeue()` is a convenience wrapper that removes the current minimum.
- Assertions are left to callers or debug builds; the implementation relies on intrusive node integrity.

## Dependencies
- Only `<stddef.h>` plus the caller-provided compare function.
- The `HEAP_EXPORT` macro uses `__attribute__((unused))` on GCC to suppress warnings when some static inline-like functions are not referenced.

## Integration Points
- `timer.c` uses this heap to order `uv_timer_t` instances by timeout and start order.
- Any intrusive libuv subsystem can embed `struct heap_node` inside a larger object and supply its own comparison routine.

## Risks
- The heap is intrusive and mutation-based; a caller that reuses a node without removing it first can corrupt the tree.
- Ordering correctness depends entirely on the supplied `less_than` function being stable and transitive.
- `heap_remove()`’s path reconstruction and swap logic are compact but easy to break if modified casually.

## Test/Build Signals
- This file is header-only and intentionally compiled into whichever C file includes it.
- Comments explicitly mention debug corruption checks and `-DNDEBUG`, indicating the intended validation mode.
- There are no platform-specific branches, so behavior should be consistent across builds.
