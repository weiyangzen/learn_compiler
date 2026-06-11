# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uif.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_uif.c`
Implements the User Logic Interface statistics/cropping block: direct CRC register readback, sink-crop selection API, stream-time crop register programming, and an SoC-specific M3-W horizontal-coordinate quirk. Dependencies are V4L2 subdev/media entity helpers and display lists; risk is mostly hardware-specific correctness, especially the halving of horizontal coordinates/width on `r8a7796`.
