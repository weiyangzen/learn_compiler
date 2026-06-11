# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_dump.h

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_dump.h`
- Purpose: Minimal declaration header for coredump entry point.
- Important symbols/config: `void panfrost_core_dump(struct panfrost_job *job);`.
- Dependencies/integration/risks/study: intentionally narrow surface; only job code needs it.
