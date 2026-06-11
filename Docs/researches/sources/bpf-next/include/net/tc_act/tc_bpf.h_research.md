# Research: sources/bpf-next/include/net/tc_act/tc_bpf.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_bpf.h`
Purpose: tc action state for executing classic or eBPF programs as traffic-control actions. Important symbols: `struct tcf_bpf`, `filter`, `bpf_fd`/`bpf_num_ops`, `bpf_ops`, `bpf_name`, `to_bpf()`. Dependencies/integration: embeds `struct tc_action` from act API and references `struct bpf_prog` or classic `sock_filter` op arrays. Risks/study notes: dual representation (`bpf_prog` vs classic ops) implies legacy compatibility and lifetime complexity around RCU-managed program replacement.
