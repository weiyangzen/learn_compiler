# Research: sources/bpf-next/io_uring/filetable.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/filetable.c`
- Purpose: fixed-file table allocation and slot management for io_uring.
- Important symbols: `io_alloc_file_tables()`, `io_free_file_tables()`, `__io_fixed_fd_install()/io_fixed_fd_install()`, `io_fixed_fd_remove()`, `io_register_file_alloc_range()`, and bitmap allocator `io_file_bitmap_get()`.
- Dependencies/integration: works with resource-node abstraction (`io_rsrc_node_*`), ring submit lock, per-ring file allocation ranges, and fixed-file registration syscalls.
- Risks/study notes: rejects installing io_uring files into fixed-file slots, uses a bitmap plus `alloc_hint`, and special-cases `IORING_FILE_INDEX_ALLOC` for automatic slot selection.
