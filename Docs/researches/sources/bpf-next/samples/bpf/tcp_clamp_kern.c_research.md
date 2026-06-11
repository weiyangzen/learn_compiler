# Research: sources/bpf-next/samples/bpf/tcp_clamp_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_clamp_kern.c`
- Purpose: cgroup `sockops` policy sample that clamps cwnd, adjusts buffers, and shortens SYN/SYN-ACK RTO for “same datacenter” IPv6 peers.
- Key pieces: returns `10` for `BPF_SOCK_OPS_TIMEOUT_INIT`; uses `bpf_setsockopt()` for `SO_SNDBUF`, `SO_RCVBUF`, and `TCP_BPF_SNDCWND_CLAMP=100`; datacenter detection is prefix equality over the first 5.5 IPv6 bytes.
- Integration/risk/study notes: same attachment model as the other TCP sockops samples; unlike most peers here, the rejected-test-port path returns `0` instead of `1`, which changes hook semantics and is worth checking; comments contain minor typos but the main risk is policy oversimplification and hard-coded values.
