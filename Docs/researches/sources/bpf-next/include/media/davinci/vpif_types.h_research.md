# Research: sources/bpf-next/include/media/davinci/vpif_types.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/davinci/vpif_types.h`
Purpose: platform-data contract for TI VPIF capture/display channel configuration. Important symbols: interface enums/structs, `vpif_subdev_info`, per-channel input/output routing structs, and top-level `vpif_display_config` / `vpif_capture_config`. Dependencies: V4L2 types, async connections, and I2C board descriptions. Risks/study notes: several pointers are mutable/non-const on capture side, routing is board-specific, and array sizes are fixed by `VPIF_*_MAX_CHANNELS`, so consumers must keep counts and async descriptor sizes consistent.
