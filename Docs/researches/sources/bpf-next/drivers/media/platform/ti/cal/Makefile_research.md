# Research: sources/bpf-next/drivers/media/platform/ti/cal/Makefile

Source group: `group-002218-53ab060c0199`
Grouped report: `Docs/researches/groups/group-002218-53ab060c0199_research.md`

## `sources/bpf-next/drivers/media/platform/ti/cal/Makefile`
Build file for TI CAL: emits `ti-cal.o` from `cal.o`, `cal-camerarx.o`, and `cal-video.o` when `CONFIG_VIDEO_TI_CAL` is enabled. This shows `cal-camerarx.c` is only one part of the CAL pipeline and depends on core/video pieces not shown here.
