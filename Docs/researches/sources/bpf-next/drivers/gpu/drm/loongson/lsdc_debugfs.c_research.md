# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_debugfs.c

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_debugfs.c`
Purpose: device-level debugfs integration for Loongson DRM. Important symbols are the info callbacks (`lsdc_identify`, `lsdc_show_mm`, `lsdc_show_gfxpll_clock`, `lsdc_show_benchmark`, `lsdc_pdev_enable_io_mem`) and `lsdc_debugfs_init()`, which binds them plus TTM debugfs. Risks/study notes: `dc_enable` actively writes PCI command bits, so this is not read-only diagnostics; it is useful for observability but not neutral instrumentation.
