# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_debugfs.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_debugfs.c`
- Debugfs exposure for IRQ counters, buffer inventory, and TTM allocator state.
- Important symbols: `qxl_debugfs_init()` registers built-in files and delegates to `qxl_ttm_debugfs_init()`; `qxl_debugfs_add_files()` lets other components extend debugfs once per file table.
- Dependencies: DRM debugfs APIs, QXL GEM object list, DMA reservation iteration.
- Integration role: operational introspection only; it does not alter device behavior.
- Risk/study note: buffer listing walks `qdev->gem.objects` without obvious external locking here, so interpretation is observational/debug-oriented rather than strongly consistent.
