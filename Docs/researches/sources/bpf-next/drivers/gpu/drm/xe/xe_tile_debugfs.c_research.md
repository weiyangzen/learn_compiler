# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_debugfs.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_debugfs.c`
- Purpose: Shared tile-specific debugfs helpers plus a small VF-safe tile debugfs set.
- Important symbols/config: `xe_tile_debugfs_simple_show()`, `xe_tile_debugfs_show_with_rpm()`, local printers for `ggtt` and `sa_info`, and `xe_tile_debugfs_register()` that creates `tileN/` directories with `i_private = tile`.
- Dependencies/integration/risk/study: Uses DRM debugfs helpers, runtime PM, GGTT dump, SA manager dump, and optional TTM VRAM manager debugfs. The `node_to_tile()`/`i_private` convention is important because other tile debugfs code reuses it.
