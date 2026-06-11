# Research: sources/bpf-next/drivers/media/platform/ti/davinci/vpif_display.h

Source group: `group-002219-8dc8ac96fcd6`
Grouped report: `Docs/researches/groups/group-002219-8dc8ac96fcd6_research.md`

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_display.h`
- Purpose: per-driver header for VPIF display state and constants.
- Important symbols: `VPIF_DISPLAY_MAX_DEVICES`, `VPIF_NUMOBJECTS`, `ISALIGNED`, `enum vpif_channel_id`, `struct common_obj`, `struct channel_obj`, `struct vpif_disp_buffer`, and `struct vpif_device`.
- Dependencies: vb2/V4L2 headers plus shared `vpif.h`.
- Integration role: defines display-side queue/state objects consumed by display ioctl, ISR, and probe code.
- Risks: comments note HBI/VBI support is not implemented, and `VPIF_NUMOBJECTS` is pinned to 1 accordingly; output indexing and channel IDs are local abstractions over hardware channels 2/3.
- Study notes: `video_obj.latest_only` exists here but is not exercised in the visible source, so it is a good candidate to verify elsewhere before assuming behavior.
