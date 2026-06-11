# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_dump.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_dump.h`
Purpose: on-disk/in-sysfs dump format description for captured failing tasks. Important symbols: file-format comments, version constants, `LIMA_DUMP_MAGIC`, `struct lima_dump_head`, `lima_dump_task`, chunk enums, and chunk payload structs. Integration role: consumed by error capture/reporting paths and exposed through the `error` sysfs binary attribute. Study note: this is a stable-ish debug ABI; versioning fields suggest compatibility matters.
