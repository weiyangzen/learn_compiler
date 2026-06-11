# Research: sources/bpf-next/drivers/media/common/saa7146/saa7146_fops.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_fops.c`
- Purpose: common V4L2/VB2 file-ops and queue-management layer for SAA7146 video/VBI devices.
- Important symbols: resource helpers `saa7146_res_get()`/`saa7146_res_free()`; DMA queue helpers `saa7146_buffer_queue()`, `saa7146_buffer_finish()`, `saa7146_buffer_next()`, `saa7146_buffer_timeout()`; `saa7146_vv_init()` sets up V4L2 device, controls, defaults, and callback wiring; `saa7146_register_device()` binds a `video_device` to a prepared VB2 queue.
- Dependencies: V4L2, vb2, common capture/VBI ops from sibling files, `struct saa7146_vv`, and extension-provided ioctl/vbi write hooks.
- Integration role: shared scaffolding used by both video and VBI pipelines; this is where the V4L2 device, control handler, and queue types are tied into the generic core.
- Risks: `saa7146_res_get()` has duplicated tests on the same bitmask, so the “locked vs already allocated” distinction is not actually real in this code; buffer sequencing relies on spinlock discipline; `vbi_write` delegation is only available for VBI TX-style devices.
- Study notes: this file is the ownership boundary between generic queue lifecycle and the lower-level programming done in `saa7146_hlp.c`, `saa7146_video.c`, and `saa7146_vbi.c`.
