# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/Makefile

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/Makefile`
- Purpose: object composition for the `st-delta` module.
- Important symbols: `st-delta-y := delta-v4l2.o delta-mem.o delta-ipc.o delta-debug.o`; conditional MJPEG objects `delta-mjpeg-hdr.o` and `delta-mjpeg-dec.o`.
- Dependencies: tied to `CONFIG_VIDEO_STI_DELTA_DRIVER` and `CONFIG_VIDEO_STI_DELTA_MJPEG`.
- Integration role: shows the core/codec split clearly: generic V4L2 + memory + IPC + debug, then codec-specific parser/decoder pieces.
- Risks: no other codec objects are linked here, so format enumeration is limited to what `delta-v4l2.c` compiles in.
- Study notes: useful map for reading order; `delta-v4l2.c` is orchestrator, MJPEG pieces plug in through `struct delta_dec`.
