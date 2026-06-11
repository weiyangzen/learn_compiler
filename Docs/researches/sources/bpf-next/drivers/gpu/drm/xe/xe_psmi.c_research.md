# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_psmi.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_psmi.c`
- Purpose: debugfs support for PSMI capture buffers, mainly allocating pinned contiguous VRAM buffers and exposing their physical addresses.
- Important symbols: `xe_psmi_init()`, `xe_psmi_debugfs_register()`, `psmi_resize_object()`, debugfs `capture_addr`, `capture_region_mask`, `capture_size` handlers.
- Dependencies/integration: uses configfs enable flag, GEM BO allocation/pinning helpers, per-device `xe->psmi` state, and DRM debugfs.
- Risks/study notes: only VRAM-backed buffers are supported here; SMEM selection is explicitly rejected. Region mask cannot change while buffers are allocated. Physical-address exposure is intentional for the userspace capture tool.
