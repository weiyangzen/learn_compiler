# Research: sources/bpf-next/drivers/video/fbdev/geode/video_cs5530.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/video_cs5530.c`
- CS5530 video-device backend for GX1: selects nearest PLL entry, programs display config bits for CRT/panel routing, and implements DPMS-style blanking.
- Important symbols are `cs5530_pll_table[]`, `cs5530_set_dclk_frequency()`, `cs5530_configure_display()`, `cs5530_blank_display()`, and the exported `cs5530_vid_ops` vtable consumed by `gx1fb_core.c`.
- Study notes: mode support is table-driven rather than computed; panel enablement is inferred from `par->panel_x > 0`; blanking logic drops flat-panel power on full powerdown only when both syncs are disabled.
