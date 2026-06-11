# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_eu_stall.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_eu_stall.c`
Purpose: implements EU-stall observation streams exposed as anon-inode fds, including user extension parsing, GT-scoped stream lifecycle, per-XeCore circular buffers, polling/read/ioctl paths, and hardware programming. Important symbols: format structs (`xe_eu_stall_data_pvc/xe2/xe3p`), `xe_eu_stall_get_sampling_rates()`, `xe_eu_stall_data_record_size()`, `xe_eu_stall_init()`, `xe_eu_stall_stream_open()`, `xe_eu_stall_enable_locked()/disable_locked()`, delayed poll work, and user-extension handlers. Dependencies/integration: uses GT topology steering macros, MCR register access, forcewake/runtime PM, observation UAPI, workqueues, anon inodes, and WA handling (`XE_GT_WA(22016596838)`). Risks/study notes: only one stream per GT is allowed; read path returns `-EIO` once when drop bits are observed to surface lost data; enable path assumes GGTT addresses fit in 32 bits for `XEHPC_EUSTALL_BASE`; polling is timer/workqueue based (`5 ms`) rather than interrupt driven; record-size selection is version/platform sensitive and asserts power-of-two size.
