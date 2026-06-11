# Research: sources/bpf-next/drivers/media/platform/renesas/sh_vou.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/sh_vou.c`
This is an older monolithic SuperH VOU output driver: platform-device probe, legacy I2C encoder subdev hookup, VB2 output queue, geometry/scaling selection, IRQ-driven buffer cycling, and TV-standard/output selection all live in one file. Important symbols are the raw register helpers, `vou_fmt[]`, scaling tables, `sh_vou_set_fmt_vid_out()`, `sh_vou_s_selection()`, and `sh_vou_isr()`; dependencies are classic V4L2/video-output plus platform data (`struct sh_vou_pdata`), and visible risks include hardcoded `MEDIA_BUS_FMT_YUYV8_2X8` assumptions, static ISR debug counters shared across instances, and a strong dependence on the external subdev honoring `set_fmt`/`set_selection`.
