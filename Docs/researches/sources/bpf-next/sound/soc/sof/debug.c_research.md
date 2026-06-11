# Research: sources/bpf-next/sound/soc/sof/debug.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/debug.c`
- Purpose: generic SOF debugfs export, firmware memory-info IPC reader, and crash/IPC dump helpers.
- Important symbols: `snd_sof_debugfs_add_region_item_iomem()`, `snd_sof_debugfs_buf_item()`, `snd_sof_dbg_init()`, `snd_sof_dsp_dbg_dump()`, `snd_sof_handle_fw_exception()`.
- Dependencies: debugfs, PM runtime, optional cached debugfs reads behind `CONFIG_SND_SOC_SOF_DEBUG_ENABLE_DEBUGFS_CACHE`, SOF IPC debug message for memory usage.
- Integration role: exposes MMIO/buffer regions to userspace, records current `fw_state`, and centralizes optional vs mandatory dump policy.
- Risks/study notes: debugfs read path aligns to 32-bit boundaries and may reject D0-only regions while suspended unless caching is enabled; exception handler can hold device active to preserve crash context.
