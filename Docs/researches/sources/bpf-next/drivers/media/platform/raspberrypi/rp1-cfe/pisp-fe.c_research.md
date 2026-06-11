# Research: sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/rp1-cfe/pisp-fe.c`
- Purpose: PiSP Front End subdevice and hardware submission layer. It validates FE configs, selectively writes dirty config blocks, manages FE start/stop, and exposes FE pads/formats to the media graph.
- Important symbols: FE register definitions, `pisp_fe_config_map[]` mapping dirty flags to struct offsets, `pisp_fe_validate_config()`, `pisp_fe_submit_job()`, `pisp_fe_start()`, `pisp_fe_stop()`, `pisp_fe_isr()`, and subdev pad ops/state init.
- Dependencies: Raspberry Pi FE config/statistics UAPI, shared CFE format helpers, runtime PM via callers, debugfs, and vb2 DMA-contig for output/stats buffer addresses.
- Integration role: sits between `cfe.c` scheduling and FE hardware. `cfe.c` copies FE config buffers from userspace, validates them here, and then passes queued vb2 buffers plus config to `pisp_fe_submit_job()`.
- Risks/study notes: config writes are incremental and depend on `dirty_flags`/`dirty_flags_extra`; correctness relies on callers preserving those flags accurately across frames. `submit_job()` only `WARN_ON()` if previous config is still queued. Format propagation/scaling support is explicitly incomplete (`TODO` comments), so current pad-format behavior is conservative.
