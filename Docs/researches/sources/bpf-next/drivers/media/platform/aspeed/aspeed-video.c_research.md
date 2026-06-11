# Research: sources/bpf-next/drivers/media/platform/aspeed/aspeed-video.c

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/aspeed/aspeed-video.c`
- Purpose: V4L2 capture driver for the ASPEED video engine, exposing JPEG/Aspeed-JPEG capture from either host VGA or BMC GFX, with dynamic mode detection, compression setup, and DMA-backed vb2 streaming.
- Important symbols: `struct aspeed_video` is the core state container; `ast2400_config`/`ast2500_config`/`ast2600_config` select SoC-specific JPEG mode bits and compressed-size readback register; large register macro block defines the HW ABI; `aspeed_video_*_jpeg_*` tables seed the HW JPEG header/DCT/quant buffers.
- Streaming/control flow: `aspeed_video_start()` powers clocks, initializes registers, detects resolution, and sets timings; `aspeed_video_start_frame()` arms compression into the first queued vb2 buffer; `aspeed_video_irq()` completes frames, handles resolution-loss watchdogs, and restarts capture; `aspeed_video_resolution_work()` reinitializes after signal/resolution changes.
- V4L2 integration: implements ioctl ops for pixel format, input selection, frame interval, DV timings, and custom controls (`V4L2_CID_ASPEED_HQ_MODE`, `V4L2_CID_ASPEED_HQ_JPEG_QUALITY`); vb2 queue uses `vb2_dma_contig_memops`; debugfs exports capture/compression/perf state.
- Dependencies: platform resources, MMIO, IRQ, reset/clock APIs, `regmap` access to SCU/GFX syscons, reserved memory + coherent DMA, V4L2 core, vb2, and the UAPI header `uapi/linux/aspeed-video.h`.
- Risks/study notes: state is split across flags, IRQ context, spinlock-protected buffer list, waitqueues, and delayed work, so race analysis matters. Resolution detection has retry/timeouts and polarity heuristics that are easy to regress. `debugfs_entry` is global rather than per-device, which is a visible multi-instance hazard.
