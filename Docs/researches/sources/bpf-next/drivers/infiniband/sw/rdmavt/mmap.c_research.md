# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mmap.c

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mmap.c`
Purpose: shared mmap infrastructure for `rdmavt` objects exposed to userspace, such as CQs and possibly other queue objects.

Important symbols: `rvt_mmap_init()`, `rvt_mmap()`, `rvt_create_mmap_info()`, `rvt_update_mmap_info()`, `rvt_release_mmap_info()`, and VMA callbacks `rvt_vma_open()`/`rvt_vma_close()`. Offsets below `MMAP_OFFSET_START` are reserved for driver-specific mappings.

Dependencies/integration: uses per-device pending mmap lists and mmap-offset allocation stored in `struct rvt_dev_info`. `rvt_create_cq()` in this subset is a direct consumer.

Risks/study notes: mmap offsets are allocated one page apart regardless of object size; the actual mapped size lives in `ip->size`. Pending mmap list ownership and kref lifetime are central to avoiding use-after-free between object destruction and VMA close.
