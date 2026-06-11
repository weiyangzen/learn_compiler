# Research: sources/bpf-next/drivers/gpu/drm/drm_buddy.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_buddy.c`
- Purpose: DRM-specific print/debug helpers for the generic GPU buddy allocator, not allocator policy or allocation logic itself.
- Important symbols/configuration: `drm_buddy_block_print()` prints block offset and size using `gpu_buddy_block_offset()` and `gpu_buddy_block_size()`; `drm_buddy_print()` dumps allocator totals plus per-order free-space counts by traversing each free RB tree.
- Dependencies/integration role: sits on top of `linux/gpu_buddy.h` and `drm_printer`; useful for debugfs, logs, or KUnit-style diagnostics of allocator state.
- Risks/study notes: `drm_buddy_print()` is O(number of free blocks) because it walks every free tree; `BUG_ON(!gpu_buddy_block_is_free(block))` means tree corruption becomes fatal during debug printing; units are intentionally mixed as KiB for chunk size / small order totals and MiB for larger totals.
