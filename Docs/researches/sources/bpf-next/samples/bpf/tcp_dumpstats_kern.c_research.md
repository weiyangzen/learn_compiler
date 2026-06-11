# Research: sources/bpf-next/samples/bpf/tcp_dumpstats_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_dumpstats_kern.c`
- Purpose: periodically dumps selected `struct bpf_tcp_sock` counters for active TCP flows via the `sockops` RTT callback.
- Key pieces: `bpf_next_dump` is `BPF_MAP_TYPE_SK_STORAGE` keyed by socket to throttle output once per second (`INTERVAL`); on `TCP_CONNECT_CB` the program enables `BPF_SOCK_OPS_RTT_CB_FLAG`; on `RTT_CB` it fetches `bpf_tcp_sock(sk)` and prints `dsack_dups`, `delivered`, `delivered_ce`, and `icsk_retransmits`.
- Integration/risk/study notes: depends on sock storage support and `bpf_tcp_sock()` availability; it is observational rather than mutating; continuous `bpf_printk()` output can be expensive, and storage is never explicitly reclaimed in userspace because it follows socket lifetime.
