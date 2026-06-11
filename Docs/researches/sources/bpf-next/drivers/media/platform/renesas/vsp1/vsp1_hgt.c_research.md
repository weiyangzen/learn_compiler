# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgt.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgt.c`
This is the 2D histogram generator counterpart: it validates a custom 12-byte hue-area control, configures crop/downscale/hue buckets at stream start, and dumps 6x32 histogram cells plus max/min/sum metadata on frame end. Key functions are `hgt_hue_areas_try_ctrl()`, `hgt_configure_stream()`, and `vsp1_hgt_frame_end()`; the visible risk is mostly usability/validation complexity, as hardware ordering constraints are enforced manually in the control callback.
