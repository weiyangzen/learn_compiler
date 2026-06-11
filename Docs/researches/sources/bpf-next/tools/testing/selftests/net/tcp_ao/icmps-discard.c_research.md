# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/icmps-discard.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/icmps-discard.c`
- Purpose: validates the default RFC5925 behavior where AO sockets ignore specified ICMP hard errors and keep the connection alive.
- Important symbols/config: nearly identical structure to `icmps-accept.c`, but without enabling `accept_icmps`; expected counter mask includes `TEST_CNT_AO_DROPPED_ICMP`.
- Core implementation: same raw-packet ICMP/ICMPv6 injection path, same server `serve_interfered()` logic, but success means the connection survives and the dropped-ICMP counters increase.
- Dependencies/integration: same as the accept variant; behavior is selected by target naming and Makefile flags rather than by runtime logic.
- Risks/study notes: because the file is almost duplicate code, divergences between the two variants can easily become maintenance bugs; when comparing behavior, focus on the `TEST_ICMPS_ACCEPT` macro and expected counter assertions rather than packet-generation code.
