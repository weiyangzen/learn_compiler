# Research: sources/bpf-next/samples/bpf/tcp_iw_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_iw_kern.c`
- Purpose: cgroup `sockops` sample that increases initial congestion window, initial receive window, and buffer sizes.
- Key pieces: test traffic is again filtered by port `55601`; returns `40` for `RWND_INIT`; on `ACTIVE_ESTABLISHED_CB` sets `TCP_BPF_IW=40`; on connect/passive-established it sets 1.5 MB send/receive buffers.
- Integration/risk/study notes: same deployment shape as the other sockops examples; passive-established does not set `TCP_BPF_IW`, only active-established does; operationally it is a narrow demonstration of helper usage, not a robust congestion policy.
