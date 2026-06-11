# Research: sources/bpf-next/drivers/media/platform/st/sti/hva/Makefile

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/hva/Makefile`
- Purpose: object list for `st-hva`.
- Important symbols: base objects `hva-v4l2.o hva-hw.o hva-mem.o hva-h264.o`; conditional `hva-debugfs.o`.
- Dependencies: `CONFIG_VIDEO_STI_HVA` and `CONFIG_VIDEO_STI_HVA_DEBUGFS`.
- Integration role: shows clean separation between V4L2 frontend, hardware executor, DMA helpers, codec backend, and optional diagnostics.
- Risks: only H.264 backend is present in this subset.
- Study notes: reading order is likely `hva-hw.*` and `hva-h264.c` first if the goal is hardware/task understanding.
