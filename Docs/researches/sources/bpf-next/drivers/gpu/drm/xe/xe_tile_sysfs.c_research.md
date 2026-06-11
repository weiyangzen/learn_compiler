# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sysfs.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_tile_sysfs.c`
- Purpose: Creates per-tile sysfs kobjects under the device and wires tile-specific sysfs subfeatures into them.
- Important symbols/config: Private `kobj_type`, `struct kobj_tile` allocation, `xe_tile_sysfs_init()`, and devm cleanup via `tile_sysfs_fini()`. Currently it also initializes VRAM frequency sysfs for the tile.
- Dependencies/integration/risk/study: Integrates with runtime device kobject hierarchy and `xe_vram_freq_sysfs_init(tile)`. Errors after `kobject_add()` unwind via `kobject_put()`, so follow-on sysfs creators should preserve that expectation.
