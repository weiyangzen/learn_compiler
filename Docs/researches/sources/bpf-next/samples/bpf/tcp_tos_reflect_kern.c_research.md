# Research: sources/bpf-next/samples/bpf/tcp_tos_reflect_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcp_tos_reflect_kern.c`
- Purpose: cgroup `sockops` sample that saves the SYN header on listen sockets and reflects the received TOS / IPv6 traffic class onto the accepted child socket.
- Key pieces: on `BPF_SOCK_OPS_TCP_LISTEN_CB` it sets `TCP_SAVE_SYN`; on `PASSIVE_ESTABLISHED_CB` it fetches `TCP_SAVED_SYN` into a local buffer sized as IPv4 or IPv6 header, extracts `iph->tos` or the IPv6 priority/flow-label-derived class, and writes it back with `IP_TOS` or `IPV6_TCLASS`.
- Integration/risk/study notes: this is a passive-side policy only; function name `bpf_basertt` is misleading and unrelated to the file’s behavior; the header buffer is sized to `sizeof(struct ipv6hdr)` and reused for IPv4, which is safe here but worth noting when adapting the pattern.
