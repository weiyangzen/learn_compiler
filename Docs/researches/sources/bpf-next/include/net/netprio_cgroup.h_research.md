# Research: sources/bpf-next/include/net/netprio_cgroup.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netprio_cgroup.h`
Provides small helpers for cgroup-based socket network priority tagging when `CONFIG_CGROUP_NET_PRIO` is enabled, with zero/no-op fallbacks otherwise. The key behavior is that `sock_update_netprioidx()` intentionally skips interrupt context, and `task_netprioidx()` relies on RCU-protected `task_css()` lookup.
