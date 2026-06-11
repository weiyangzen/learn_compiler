# Research: sources/bpf-next/include/uapi/linux/taskstats.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/taskstats.h`
Purpose: versioned per-task accounting and delay-statistics ABI over generic netlink. Important symbols: `TASKSTATS_VERSION 17`, large append-only `struct taskstats`, command/type/attribute enums, and `TASKSTATS_GENL_NAME/VERSION`; depends on `<linux/types.h>` and `<linux/time_types.h>`. Integration role: kernel reports task exit/live statistics, including CPU, I/O, memory, context switches, and delay maxima/timestamps. Risks/study: versioning and 64-bit alignment rules are explicit, many fields are only meaningful when specific accounting is enabled, and consumers must tolerate newer tail fields.
