# Research: sources/bpf-next/include/net/cls_cgroup.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/cls_cgroup.h`
Purpose: helpers for the `net_cls` cgroup traffic classifier. Important symbols: `struct cgroup_cls_state`, `task_cls_classid()`, `sock_update_classid()`, `task_get_classid()`. Dependencies/integration: reads cgroup CSS state under RCU, writes classids into `sock_cgroup_data`, and is used by classifier / packet enqueue paths. Risks/study notes: interrupt context always returns `0`; softirq handling is special because `current` is unreliable there, so the code falls back to the socket’s stored classid and assumes callers disabled BH around `dev_queue_xmit()`.
