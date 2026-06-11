# Research: sources/bpf-next/drivers/media/pci/zoran/zoran_driver.c

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/zoran/zoran_driver.c`
- Purpose: V4L2-facing capture/format/queue layer for the Zoran driver, covering raw capture and MJPEG capture/playback modes on top of vb2 DMA-contig.
- Important symbols/config: `zoran_formats[]` enumerates raw RGB/YUV plus MJPEG; ioctls implement format, norm, input, crop/selection, and streaming control; queue ops are `zr_video_qops`; `zr_vb2_start_streaming()` chooses raw vs JPEG init path based on `map_mode`; `zr_set_buf()` programs raw capture buffer addresses.
- Dependencies/integration: leans on `zoran_device.c` for hardware actions and `zoran_card.c`/`zoran.h` for validated settings and board limits; `zoran_template` is used during device registration.
- Risks: raw and compressed modes share one queue/device with mode-dependent semantics; `zoran_v4l_set_format()` overwrites `buffer_size` before comparing against itself, so the “available buffer size” check does not enforce a preexisting capacity; output/playback support is partially disabled/commented yet still shapes mode naming.
- Study notes: `map_mode` is the key dispatcher for almost every ioctl and queue path; MJPEG format setters rewrite decimation/crop indirectly instead of preserving requested dimensions exactly.
