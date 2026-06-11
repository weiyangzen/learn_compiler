# Research: sources/bpf-next/drivers/media/common/saa7146/saa7146_video.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_video.c`
- Purpose: video capture format handling, VB2 queue ops, V4L2 ioctl implementation, and video-buffer pagetable construction for SAA7146.
- Important symbols: `formats[]` defines supported packed/planar pixel formats and hardware translation codes; `saa7146_pgtable_build()` builds one or three DMA page tables depending on planar layout; `vidioc_try_fmt_vid_cap()` constrains frame sizes/fields/stride; `video_begin()`/`video_end()` manage capture resources; `video_qops` defines buffer lifecycle.
- Dependencies: V4L2 core, vb2 DMA-SG, format metadata consumed by `saa7146_hlp.c`, and device state in `struct saa7146_vv`.
- Integration role: user-facing video ioctl layer above the capture-engine helpers; paired with `saa7146_set_capture()` when queued buffers activate.
- Risks: planar pagetable splitting relies on image-size arithmetic and assumes contiguous page-table semantics; several comments call out hardware inability to do packed byte-swapped formats; standard changes are blocked while either video or VBI streaming is active.
- Study notes: the format table and `saa7146_pgtable_build()` are the key ABI pieces because they define how userspace buffer layouts map onto the chip’s DMA engines.
