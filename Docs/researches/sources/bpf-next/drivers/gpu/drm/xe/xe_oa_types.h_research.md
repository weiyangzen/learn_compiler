# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_oa_types.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_oa_types.h`
- Purpose: shared type definitions for OA formats, OA units, device-level OA state, OA buffer state, and per-stream runtime state.
- Important symbols/configuration: `enum xe_oa_format_name`, `struct xe_oa_format`, `struct xe_oa_regs`, `struct xe_oa_unit`, `struct xe_oa`, `struct xe_oa_buffer`, and `struct xe_oa_stream`; `DEFAULT_XE_OA_BUFFER_SIZE` is `SZ_16M`.
- Dependencies/integration/risks: this file encodes the ownership model for OA streams, syncs, buffers, forcewake refs, and per-GT OA-unit arrays; reading it first makes `xe_oa.c` much easier.
