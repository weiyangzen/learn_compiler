# Research: sources/bpf-next/lib/generic-radix-tree.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/generic-radix-tree.c`
- Purpose: sparse, page-granular radix storage for arbitrary byte-addressed objects, with on-demand node allocation.
- Important symbols: `__genradix_ptr()` lookup, `__genradix_ptr_alloc()` allocating lookup/growth path, iterator helpers `__genradix_iter_peek()` and `_peek_prev()`, `__genradix_prealloc()`, and `__genradix_free()`.
- Dependencies: generic radix types/macros from `<linux/generic-radix-tree.h>`, atomic/cmpxchg primitives, `ilog2`, and node alloc/free helpers defined by the genradix layer.
- Integration role: provides the out-of-line implementation for generic-radix APIs used as sparse arrays or expandable object stores in other subsystems.
- Risks: concurrency is handled with lockless cmpxchg-based publication, so callers rely on the header’s memory-ordering model; failed preallocation leaves a partially grown tree; free is whole-tree only.
- Study notes: the root pointer encodes both node address and tree depth; `__genradix_ptr_alloc()` can consume a caller-supplied preallocated node to avoid allocation in critical paths; iterator code restarts when the current traversal path becomes invalid.
