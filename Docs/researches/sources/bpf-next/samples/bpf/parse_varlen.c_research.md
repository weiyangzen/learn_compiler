# Research: sources/bpf-next/samples/bpf/parse_varlen.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/parse_varlen.c`
More capable parser sample that handles stacked VLANs, IPv4/IPv6, IP-in-IP, IPv6-in-IPv6, TCP, and UDP, again dropping traffic related to port 9 or HTTP. Important helpers are `parse_ipv4`, `parse_ipv6`, `tcp`, `udp`, and repeated bounds checks as offsets advance. Dependencies are standard network headers and `ip_is_fragment`. Risk is partial protocol coverage: extension headers beyond the few explicit cases are ignored, and manual offset logic is easy to get wrong.
