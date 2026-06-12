# Research: sources/gcc/gcc/analyzer/supergraph-manipulation.h

## Purpose
`supergraph-manipulation.h` provides a small shared utility layer for supergraph transformation passes. In this subset it defines a duplicate-suppressing worklist used by location fixup and simplification passes.

## Important APIs/Data Structures
- Namespace `ana::supergraph_manipulation`.
- `worklist`:
  - `std::deque<supernode *> m_queue`: FIFO queue of pending nodes.
  - `auto_bitmap m_indices`: membership bitmap keyed by `supernode::m_id`.
  - `ensure_node_queued(supernode *, logger *)`: idempotent enqueue with optional logging.
  - `pop()`: dequeue and clear bitmap membership, returning `nullptr` when empty.

## Control Flow
- Construction clears the bitmap so membership starts empty.
- `ensure_node_queued` checks `bitmap_bit_p` on `node->m_id`; already-queued nodes are ignored, otherwise the node is appended and its bit set.
- `pop` removes the oldest queued node, clears its bit, and returns it; empty queues return `nullptr`.
- The structure is deliberately minimal and leaves all pass-specific processing logic to callers.

## Dependencies
- Requires `supernode` and `ana::logger` definitions from including translation units.
- Uses GCC bitmap support (`auto_bitmap`, `bitmap_clear`, `bitmap_set_bit`, `bitmap_clear_bit`, `bitmap_bit_p`) and `std::deque`.
- Guarded by `ENABLE_ANALYZER`.

## Integration Points
- Used by `supergraph-fixup-locations.cc` to propagate source locations.
- Used by `supergraph-simplify.cc` to revisit nodes after edge rewrites and deletions.
- The bitmap membership relies on stable node IDs, so it assumes coordination with supergraph creation/sorting logic.

## Risks
- Membership is keyed solely by `m_id`; if a manipulation pass mutates node IDs while reusing the worklist, bookkeeping would become invalid.
- The utility is queue-only and does not encode priority or reachability semantics, so callers must avoid starvation or repeated useless requeueing themselves.
- Because the header is tiny and unnamespaced beyond `supergraph_manipulation`, any future expansion could easily accumulate pass-specific coupling.

## Test/Build Signals
- No dedicated tests or assertions beyond bitmap behavior and optional logs.
- Its main signal is deterministic queue suppression in higher-level passes, visible through simplification/fixup logs.
