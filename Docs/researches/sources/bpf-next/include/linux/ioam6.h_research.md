# Research: sources/bpf-next/include/linux/ioam6.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/ioam6.h`
- Purpose: thin kernel wrapper for IPv6 IOAM UAPI definitions.
- Important symbols/config: only includes `<uapi/linux/ioam6.h>`.
- Dependencies/integration/risks/study notes: integration is ABI exposure without extra kernel-side helpers. Study value is minimal here; semantics live in the UAPI header or implementation files, not this wrapper.
