# Research: sources/bpf-next/include/net/netns/core.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/core.h`
Stores a small set of core per-netns sysctls and related proc/RPS pointers. It is mostly a passive container; the only real study note is that availability of some fields depends on `CONFIG_PROC_FS`, `CONFIG_RPS`, and `CONFIG_SYSCTL`.
