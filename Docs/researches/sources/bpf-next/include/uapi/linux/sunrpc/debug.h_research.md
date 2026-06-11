# Research: sources/bpf-next/include/uapi/linux/sunrpc/debug.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sunrpc/debug.h`
Purpose: exports SUNRPC/NFS debug bitmasks and sysctl enum ids. Important symbols: `RPCDBG_*`, `RPCDBG_ALL`, and `CTL_*DEBUG` enum values used under the sunrpc sysctl subtree. Integration role: userspace tools can read/set module debug masks via sysctl interfaces. Risks/study: all values are stable control-plane ABI; the comments tie them to dynamic sysctl registration.
