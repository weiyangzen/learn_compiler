# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/icmps-accept.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/icmps-accept.c`
- Purpose: validates the mode where AO sockets accept otherwise hard ICMP errors (`TEST_ICMPS_ACCEPT` build variant).
- Important symbols/config: `tcpao_icmps="TCPAODroppedIcmps"`, AF-dependent counter names (`InDestUnreachs` vs `Icmp6InDestUnreachs`), and macros `test_icmps_fail` / `test_icmps_ok` flipped by `TEST_ICMPS_ACCEPT`.
- Core implementation: server enables AO plus `accept_icmps`, then sets `IP_RECVERR`/`IPV6_RECVERR` and keeps serving while the client continuously sends data and injects raw ICMP/ICMPv6 destination-unreachable packets built by hand.
- Dependencies/integration: requires raw socket capability, TCP repair access on the client (`get_rcv_nxt()`), and extensive `aolib` support for counters, messaging, synchronization, and trace-friendly failure handling.
- Risks/study notes: the client loops forever until the connection breaks; the test’s actual verdict comes from the server side surviving long enough and counters increasing. Packet crafting code is ABI-sensitive and duplicated in the discard variant.
