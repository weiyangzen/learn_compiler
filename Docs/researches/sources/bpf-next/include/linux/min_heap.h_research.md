# Research: sources/bpf-next/include/linux/min_heap.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/min_heap.h`
Purpose: generic min-heap utility for kernel code, with both inline fast paths and out-of-line function declarations.

Important symbols/configuration:
- `MIN_HEAP_PREALLOCATED`/`DEFINE_MIN_HEAP` generate typed heap structs containing `nr`, `size`, `data`, and optional embedded storage.
- `struct min_heap_callbacks` provides a `less` comparator and optional custom `swp`.
- Inline APIs cover init, peek, full, sift up/down, heapify, pop, pop-push, push, and delete; macro wrappers preserve type information.
- Internal swap helpers choose between 64-bit, 32-bit, byte-wise, or user-provided swap based on alignment and size.

Dependencies: `linux/bug.h`, `string.h`, `types.h`; relies on GNU C extensions like `typeof`, pointer arithmetic on `void *`, and `container_of`.

Integration role: gives subsystems a reusable heap implementation without committing to a single element type or comparator.

Risks:
- The inline code assumes `heap->data` element layout exactly matches the typed wrapper macros; misuse with manually built structs will break.
- `WARN_ONCE` only diagnoses empty/full misuse; it does not prevent logical corruption after bad comparators or inconsistent swap functions.
- `parent()` and sift logic operate on byte offsets for performance; this is compact but harder to audit than index-based code.
- `void *` arithmetic is a GNU extension, acceptable in kernel C but not portable beyond it.

Study notes: the API is intentionally split between typed macro frontends and an erased `min_heap_char` backend. Understanding that pattern is key to reading users.
