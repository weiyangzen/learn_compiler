# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_module.h

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_module.h`
Internal header exposing TTM-wide shared symbols. It defines `TTM_PFX`, forward-declares `ttm_device`, and exports `ttm_debugfs_root` plus `ttm_sys_man_init()`. Its role is glue across `ttm_device.c`, `ttm_bo.c`, and `ttm_pool.c`; study note: it intentionally exposes very little, so most subsystem coupling happens through external DRM/TTM public headers instead.
