# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mmap.c

Source group: `group-002008-d9f3abeb0040`
Grouped report: `Docs/researches/groups/group-002008-d9f3abeb0040_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_mmap.c`
- Purpose: userspace mmap support for RXE queues and similar vmalloc-backed objects.
- Important symbols: `struct rxe_mmap_info`, `rxe_create_mmap_info()`, `rxe_mmap()`, `rxe_mmap_release()`, VMA open/close handlers.
- Dependencies: vmalloc-backed buffers, `ib_ucontext`, pending-mmap lists protected by `pending_lock`, and VMA remap helpers.
- Integration role: enables userspace verbs consumers to map CQ/QP/SRQ buffers allocated in the kernel.
- Risks: lifetime is reference-counted across object ownership and VMA mappings. `rxe_mmap()` trusts offset matching against a pending list; incorrect offset or size is rejected.
- Study notes: compare conceptually with rdmavt’s mmap-info usage; both stage objects on a pending list until userspace calls `mmap()`.
