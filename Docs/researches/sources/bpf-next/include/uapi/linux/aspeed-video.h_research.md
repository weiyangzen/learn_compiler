# Research: sources/bpf-next/include/uapi/linux/aspeed-video.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/aspeed-video.h`
- Purpose: ASPEED V4L2 control extensions for video capture/encoding.
- Important symbols/configuration: input enum `VIDEO_INPUT_VGA`/`GFX`; custom controls `V4L2_CID_ASPEED_HQ_MODE` and `V4L2_CID_ASPEED_HQ_JPEG_QUALITY`.
- Dependencies/integration: builds on generic V4L2 control ID ranges.
- Risks: only control IDs are provided here; value ranges/behavior live elsewhere.
- Study notes: this is a minimal extension header for userspace control enumeration.
