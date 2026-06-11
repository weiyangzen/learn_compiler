# Research: sources/bpf-next/include/linux/ioam6_genl.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/ioam6_genl.h`
- Purpose: thin wrapper for IPv6 IOAM generic-netlink UAPI.
- Important symbols/config: only includes `<uapi/linux/ioam6_genl.h>`.
- Dependencies/integration/risks/study notes: same pattern as `ioam6.h`; this header mainly establishes the kernel-side include path for the UAPI contract.
