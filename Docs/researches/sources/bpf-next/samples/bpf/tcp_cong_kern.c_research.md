# Research: sources/bpf-next/samples/bpf/tcp_cong_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_cong_kern.c`
- Purpose: cgroup `sockops` sample that switches eligible IPv6 flows to `dctcp` and requests ECN.
- Key pieces: for same-datacenter IPv6 peers, handles `BPF_SOCK_OPS_NEEDS_ECN` by replying `1`, and on active/passive established callbacks calls `bpf_setsockopt(... TCP_CONGESTION, "dctcp")`.
- Integration/risk/study notes: depends on kernel congestion-control availability and cgroup sockops support; test gating again hinges on port `55601`; unsupported ops and out-of-policy flows reply `-1`, so users studying behavior should distinguish “hook ran” from “policy accepted”.
