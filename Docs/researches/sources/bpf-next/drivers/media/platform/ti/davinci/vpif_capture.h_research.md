# Research: sources/bpf-next/drivers/media/platform/ti/davinci/vpif_capture.h

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_capture.h`
- Purpose: per-driver header for VPIF capture state.
- Important symbols: device-count/object constants, `enum vpif_channel_id`, `struct common_obj` for queue/buffer state and offsets, `struct channel_obj` for one capture node, `struct vpif_cap_buffer`, `struct video_obj`, and top-level `struct vpif_device`.
- Dependencies: vb2 DMA-contig, V4L2 device types, and shared VPIF definitions.
- Integration role: establishes the capture driver’s object graph used across probe, ioctls, and ISR paths.
- Risks: `VPIF_NUMBER_OF_OBJECTS` is fixed at 1, so VBI/HBI expansion would require touching several loops/arrays; `common_obj` keeps both queue state and format state, making locking discipline important.
- Study notes: compare `common_obj` here with the display variant; they are similar but not identical in fields and semantics.
