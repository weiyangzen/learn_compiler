# Research: sources/bpf-next/samples/bpf/sockex1_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sockex1_kern.c`
Socket-filter BPF program that reads the IPv4 protocol byte for outgoing packets and accumulates total bytes per protocol in `my_map`. It uses legacy `load_byte` access and filters on `skb->pkt_type == PACKET_OUTGOING`. Integration role is the kernel side of a basic loopback traffic byte counter. Risk is narrow protocol parsing and dependence on legacy helper style.
