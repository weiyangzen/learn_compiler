# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_ancestor.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_ancestor.c`
TC program that logs ancestor cgroup IDs for UDP packets matching `dport`, storing four levels in `cgroup_ids[]` via `bpf_skb_ancestor_cgroup_id()`. Role is ancestor lookup coverage and CO-RE casting of `skb->sk` to `struct sock`.
