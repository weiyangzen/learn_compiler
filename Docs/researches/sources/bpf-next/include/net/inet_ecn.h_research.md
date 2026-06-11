# Research: sources/bpf-next/include/net/inet_ecn.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_ecn.h`
- Purpose: ECN encode/decode/manipulation helpers for IPv4, IPv6, sockets, and tunnel encapsulation/decapsulation.
- Important symbols: ECN constants, socket transmit helpers, IPv4/IPv6 CE/ECT1 mutators, `INET_ECN_encapsulate()`, decapsulation logic, and skb DS-field access.
- Dependencies/integration: interacts with IP/IPv6 headers, checksum adjustment, socket TOS/tclass fields, VLAN-protocol dispatch, and tunnel RFC behavior.
- Risks/study notes: decapsulation distinguishes “log-worthy broken”, “drop”, and “success” outcomes; IPv6 header ECN changes must compensate `CHECKSUM_COMPLETE`, unlike IPv4.
