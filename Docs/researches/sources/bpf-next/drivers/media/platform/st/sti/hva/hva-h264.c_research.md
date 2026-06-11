# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/hva-h264.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-h264.c`
- Purpose: H.264 encoder backend that builds hardware task descriptors and manages codec-private buffers.
- Important symbols: large task ABI structs `hva_h264_td`/`hva_h264_po`, profile table `h264_infos_list[]`, `hva_h264_prepare_task()`, NAL helpers for slice header/SEI/filler data, and exported encoders `nv12h264enc` / `nv21h264enc`.
- Dependencies: `hva.h`, `hva-hw.h`, V4L2 H.264 control enums, and HVA DMA allocators.
- Integration role: converts V4L2 controls plus input/output buffers into a hardware command buffer, executes it through `hva_hw_execute_task()`, then post-processes the produced stream size and optional filler NAL.
- Risks: ABI here is hardware-specific and densely packed; many constants are magic firmware/hardware values; SPS/PPS presence is assumed in keyframe output buffers prepared elsewhere; framerate correction for numerators `>= 536` silently rescales bitrate.
- Study notes: `hva_h264_prepare_task()` is the central function. It mixes policy (bitrate/level clipping), memory layout, ESRAM placement, and NAL bookkeeping in one place.
