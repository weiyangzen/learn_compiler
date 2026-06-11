# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_skb_sk_lookup_kern.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_skb_sk_lookup_kern.c`
Ingress cgroup_skb program parsing IPv6/TCP headers, reconstructing a reverse tuple, looking up the peer via `bpf_sk_lookup_tcp()`, and checking equality of current and ancestor cgroup IDs. Integration role is combining packet parsing with socket lookup and cgroup lineage helpers.
