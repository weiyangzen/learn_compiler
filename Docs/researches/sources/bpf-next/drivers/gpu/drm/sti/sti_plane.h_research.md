# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_plane.h

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_plane.h`
Defines the shared plane abstraction. Important symbols: descriptor encoding via `STI_PLANE_TYPE_SHIFT`/`STI_PLANE_TYPE_MASK`, enums for type/id/descriptor (`STI_GDP_0`..`STI_BACK`), `enum sti_plane_status`, `struct sti_fps_info`, and `struct sti_plane`. Integration role: all hardware planes embed this and share lifecycle/status semantics. Risk: status transitions are informal protocol across many files; there is no central state machine enforcement.
