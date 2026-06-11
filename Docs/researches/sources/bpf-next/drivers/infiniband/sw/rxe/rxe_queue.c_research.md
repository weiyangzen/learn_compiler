# Research: sources/bpf-next/drivers/infiniband/sw/rxe/rxe_queue.c

Source group: `group-002009-cd26961d9a7c`
Grouped report: `Docs/researches/groups/group-002009-cd26961d9a7c_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rxe/rxe_queue.c`
- Purpose: Queue allocation, mmap metadata plumbing, reset, resize, and cleanup for shared RXE circular buffers.
- Important symbols: `do_mmap_info()` prepares userspace-visible mmap descriptors; `rxe_queue_init()` rounds element size and slot count to powers of two and allocates `vmalloc_user()` backing; `rxe_queue_resize()` swaps a resized queue in place after copying live entries; `rxe_queue_cleanup()` tears down mapping state.
- Dependencies/config: Uses `vmalloc_user`, RXE mmap helpers (`rxe_create_mmap_info`, `rxe_mmap_release`), and queue shape definitions from `rxe_queue.h`.
- Integration role: Underlies SQ/RQ/CQ/SRQ ring buffers shared between kernel and userspace.
- Risks/study notes: Resizing is lock-sensitive and intentionally swaps headers so existing `struct rxe_queue *` pointers remain valid. Caller-provided locks must match queue ownership rules.
