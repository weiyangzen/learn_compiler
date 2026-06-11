# Research: sources/bpf-next/drivers/media/platform/ti/cal/cal.c

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/cal/cal.c`
- Purpose: CAL core/platform driver. It owns probe/remove, SoC data, global format tables, context preparation, IRQ handling, async subdevice binding, media-device lifecycle, and runtime resume hardware setup.
- Important symbols: `cal_formats` and lookup helpers, SoC-specific `cal_data` tables, context resource management (`cal_reserve_pix_proc`, `cal_ctx_prepare/start/stop`), IRQ path (`cal_irq`, `cal_irq_handle_wdma`, `cal_update_seq_number`), async notifier callbacks, and `cal_probe`/`cal_remove`.
- Dependencies: platform/OF APIs, clocks, regmap/syscon, runtime PM, V4L2 async/media-device APIs, DMA-contig vb2 support, and register definitions in `cal_regs.h`.
- Integration role: connects CAL hardware, CAMERARX PHY subdevices, and per-context video nodes. It allocates contexts, binds remote camera subdevices, builds media links, and drives DMA/interrupt sequencing during capture.
- Risks: DMA state transitions rely on start/end IRQ ordering heuristics, especially for short embedded-data frames; pixel-processor reservation is global and capped at four; `cal_get_remote_frame_desc_entry()` assumes a single frame-desc entry; probe path behavior diverges significantly between legacy and MC mode.
- Study notes: the capture critical path is `cal_probe()` -> context creation -> async bind -> `cal_ctx_v4l2_register()` -> `cal_start_streaming()` in `cal-video.c` -> `cal_ctx_prepare/start()` here -> WDMA IRQ completion loop.
