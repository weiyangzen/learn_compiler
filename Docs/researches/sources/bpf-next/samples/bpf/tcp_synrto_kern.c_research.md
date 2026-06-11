# Research: sources/bpf-next/samples/bpf/tcp_synrto_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_synrto_kern.c`
- Purpose: cgroup `sockops` sample that shortens SYN/SYN-ACK retransmission timeout to `10` ms for same-datacenter IPv6 peers.
- Key pieces: only handles `BPF_SOCK_OPS_TIMEOUT_INIT`; IPv6 prefix comparison matches the first 5.5 bytes; reply is `10` on match, `-1` otherwise.
- Integration/risk/study notes: another minimal sockops policy example with DEBUG trace output and port `55601` test gating; policy quality depends entirely on the address-prefix heuristic; useful mainly as a template for timeout override semantics.
