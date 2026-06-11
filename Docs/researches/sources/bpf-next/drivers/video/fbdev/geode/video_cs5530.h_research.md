# Research: sources/bpf-next/drivers/video/fbdev/geode/video_cs5530.h

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/video_cs5530.h`
- Pure register-definition header for the CS5530 video block; exposes offsets and bit masks for video config, display config, palette, and dot-clock programming.
- Integration role is ABI-like: `video_cs5530.c` uses these constants directly, while `gx1fb_core.c` only consumes the higher-level ops table.
- Study note: most fields are low-level policy knobs (sync polarity, DAC/panel power, palette bypass, pixel format); this file is the authoritative map for CS5530 register semantics visible in this subset.
