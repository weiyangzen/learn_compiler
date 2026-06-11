# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_ms.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_ms.h`
- Purpose: declares metric-streamer instance state and ioctl/cleanup entrypoints.
- Important symbols: `struct ivpu_ms_instance` captures BO, mask, double-buffer addresses/pointers, and leftover-copy state.
- Dependencies: uses `list_head` and opaque BO/device/file structs.
- Integration role: shared state definition consumed by file-private management code.
- Risks: leftover byte tracking is raw pointer arithmetic into BO-mapped memory; callers must serialize through `ms_lock`.
- Study notes: the header exposes cleanup helpers both per-file and device-wide, matching PM reset behavior.
