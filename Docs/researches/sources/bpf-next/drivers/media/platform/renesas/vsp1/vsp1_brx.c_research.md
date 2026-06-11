# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_brx.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_brx.c`
This implements the blend/ROP units (BRU/BRS): V4L2 subdev format/compose handling on multiple sink pads and stream-time programming of BRU/BRS blend, routing, background color, and premultiplied-alpha behavior into display lists. Important pieces are `brx_try_format()`, `brx_set_selection()`, `brx_configure_stream()`, and the `V4L2_CID_BG_COLOR` control; the integration role is “multi-input compositor in a VSP1 pipeline,” and a visible limitation is that blending policy is mostly hardcoded with only background color exposed.
