# Research: sources/bpf-next/drivers/xen/privcmd-buf.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/privcmd-buf.c`
Purpose: `/dev/xen/hypercall` mmap buffer backend that allocates shared anonymous pages for hypercall argument buffers and tracks them per file/VMA.

Important symbols/configuration:
- `struct privcmd_buf_private` owns a file-local list of active VMA allocations.
- `struct privcmd_buf_vma_private` holds refcount-like `users`, page count, and the allocated page array.
- `privcmd_buf_mmap()` allocates zeroed pages, maps them with `vm_map_pages_zero()`, and attaches VMA ops.
- `privcmd_buf_vma_fault()` always returns `SIGBUS`; mappings must already be backed.

Dependencies:
- Shared `privcmd.h` declarations, Linux miscdevice/file/VMA APIs.

Integration role:
- Supplies mmap-able hypercall buffers for the Xen privcmd stack without involving grant tables or foreign mappings.

Risks:
- Release path forcibly frees all file-owned VMAs still on the list; correctness depends on VMA open/close reference accounting.
- Only shared mappings are accepted.
- Any page allocation shortfall tears down the whole VMA allocation.

Study notes:
- This is a small self-contained allocator/tracker.
- The VMA list is file-scoped, not global, which keeps teardown simple.
