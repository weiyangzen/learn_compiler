# Research: sources/bpf-next/drivers/media/platform/video-mux.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/video-mux.c`
- Purpose: V4L2 subdevice implementing a graph-controlled video input mux backed by the generic mux-control framework; one source pad, N sink pads, with link state selecting the active input.
- Important symbols/deps: `struct video_mux`, `video_mux_link_setup()`, `video_mux_s_stream()`, `video_mux_set_format()`, async notifier helpers, `mux_control_try_select()/deselect()`, `v4l2_create_fwnode_links()`. `video_mux_format_mbus_default` seeds all pads with a 1x1 `MEDIA_BUS_FMT_Y8_1X8` format.
- Integration/risk/study notes: the active sink pad is single-owner (`-EBUSY` if another is already enabled); source format mirrors the active sink; `s_stream` forwards to the upstream subdev found through the active sink link. Main risks are graph configuration errors (`-ENOLINK`, non-subdev upstream), and format behavior is intentionally permissive except for rejecting LVDS/vendor-specific mbus codes by coercing to `Y8_1X8`.
