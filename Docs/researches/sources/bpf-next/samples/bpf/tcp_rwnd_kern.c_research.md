# Research: sources/bpf-next/samples/bpf/tcp_rwnd_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_rwnd_kern.c`
- Purpose: cgroup `sockops` sample that enlarges initial receive window for IPv6 peers that are not in the same datacenter.
- Key pieces: only meaningful on `BPF_SOCK_OPS_RWND_INIT`; compares the first 5.5 bytes of local/remote IPv6 addresses and sets `skops->reply = 40` when they differ.
- Integration/risk/study notes: highly focused single-op sample, with the familiar port `55601` test gate and DEBUG logging; because `rv` defaults to `-1`, non-matching cases explicitly signal “no override”; comments say “advertized” and use a simplified topology heuristic.
