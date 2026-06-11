# Research: sources/bpf-next/samples/bpf/tcp_basertt_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_basertt_kern.c`
- Purpose: cgroup `sockops` sample that overrides TCP base RTT to `80` microseconds for IPv6 peers deemed to be in the same datacenter and using congestion control `"nv"`.
- Key pieces: only handles `BPF_SOCK_OPS_BASE_RTT`; compares the first 5.5 bytes of local/remote IPv6 addresses; fetches `TCP_CONGESTION` with `bpf_getsockopt()` and sets `skops->reply`.
- Integration/risk/study notes: intended for `bpftool cgroup attach ... sock_ops`; DEBUG `bpf_printk()` adds noise and overhead; policy is hard-coded and simplistic, and unsupported ops return `-1` via `reply` while the program still returns `1` to indicate handled hook execution.
