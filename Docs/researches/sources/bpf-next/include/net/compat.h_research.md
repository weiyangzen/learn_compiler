# Research: sources/bpf-next/include/net/compat.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/compat.h`
Purpose: 32-bit compat ABI definitions for socket messaging, control messages, multicast group operations, and legacy routing entries. Important symbols: `compat_msghdr`, `compat_mmsghdr`, `compat_cmsghdr`, `compat_rtentry`, compat multicast structs, and conversion prototypes such as `get_compat_msghdr()`. Dependencies/integration: used by compat syscall glue for networking on mixed 32/64-bit kernels. Risks/study notes: packed/aligned layout is ABI-critical; the unioned `compat_group_filter` supports both fixed and flex-array views, so size calculations must be exact.
