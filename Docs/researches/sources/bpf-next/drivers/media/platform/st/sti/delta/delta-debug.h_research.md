# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-debug.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-debug.h`
- Purpose: declarations for DELTA debug-formatting helpers.
- Important symbols: prototypes for the three functions from `delta-debug.c`.
- Dependencies: requires forward visibility of `struct delta_streaminfo`, `struct delta_frameinfo`, and `struct delta_ctx`.
- Integration role: lightweight bridge so other files can log consistent stream/frame summaries.
- Risks: none beyond usual forward-declaration coupling.
- Study notes: minimal header; behavior is entirely in the `.c` file.
