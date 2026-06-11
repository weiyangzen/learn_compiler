# Research: sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/pisp_be.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/raspberrypi/pisp_be/pisp_be.c`
- Purpose: multi-node V4L2/media driver for Raspberry Pi’s PiSP Back End ISP block. It exposes several input/output video nodes plus a config metadata node, collects buffers into hardware jobs, validates/sanitizes configuration, and submits tiled work to the ISP.
- Important symbols: `enum pispbe_node_ids`, `node_desc[]`, `struct pispbe_node`, `struct pispbe_job_descriptor`, `struct pispbe_dev`, `pispbe_prepare_job()`, `pispbe_schedule()`, `pispbe_isr()`, `pisp_be_validate_config()`, and the per-node vb2/ioctl helpers. `pispbe_queue_job()` is the hardware submission point.
- Dependencies: V4L2/media-controller core, vb2 DMA-contig, runtime PM/clock/IRQ APIs, `uapi/linux/media/raspberrypi/pisp_be_config.h`, and the local format table in `pisp_be_formats.h`. It also uses coherent DMA memory to cache copied config buffers.
- Integration role: acts as a media subdevice plus eight `/dev/video*` endpoints. Userspace provides image/meta buffers and BE tile configs; the driver copies configs, translates/overrides DMA addresses and enable bits, and drives the hardware queue/interrupt loop.
- Risks/study notes: buffer/job assembly spans multiple nodes and list heads; that cross-node coordination is the main place to audit for locking/order issues. The driver intentionally copies most config words straight from userspace while only sanitizing addresses/enables, so config validation boundaries matter. `stop_streaming()` may return buffers out of order by comment. Wallpaper-format output size validation is explicitly TODO.
