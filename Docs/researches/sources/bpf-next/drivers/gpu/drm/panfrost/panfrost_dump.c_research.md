# Research: sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_dump.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panfrost/panfrost_dump.c`
- Purpose: Devcoredump support for capturing GPU register state and active BO contents on job timeout/fault.
- Important symbols/config: `panfrost_core_dump()` is one-shot gated by module param `dump_core`; builds a vmalloc-backed dump containing register blocks, optional BO-to-physical-page map, and raw BO data, then emits it via `dev_coredumpv()`.
- Dependencies/integration/risks/study: invoked from job timeout handling; depends on GEM mappings/sgtables and dump format structs from external headers; risks are potentially large allocations during failure handling and the assumption that BO size aligns with `PAGE_SIZE`.
