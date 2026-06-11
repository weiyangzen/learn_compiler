# Research: sources/bpf-next/drivers/media/platform/st/sti/bdisp/Makefile

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/Makefile`
Build recipe for the BDISP driver. When `CONFIG_VIDEO_STI_BDISP` is enabled it links `bdisp.o`, composed from `bdisp-v4l2.o`, `bdisp-hw.o`, and `bdisp-debug.o`. Study note: this makes `bdisp-debug.c` optional-but-linked whenever the driver is built, not behind a separate debug config.
