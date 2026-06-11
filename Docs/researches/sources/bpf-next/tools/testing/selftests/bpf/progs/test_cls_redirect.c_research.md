# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect.c`
Large TC classifier implementing GUE/UNIGUE decapsulation, packet classification, and forwarding/local-delivery decisions while collecting per-CPU metrics. Core pieces are the `buf_t` parsing helpers, IP/ICMP/TCP/UDP classifiers, `accept_locally()`, `forward_with_gre()`, `forward_to_next_hop()`, and next-hop parsing from encapsulation headers; risks are extensive verifier-sensitive pointer arithmetic, checksum/TTL updates, MTU enforcement, and subtle packet-layout assumptions.
