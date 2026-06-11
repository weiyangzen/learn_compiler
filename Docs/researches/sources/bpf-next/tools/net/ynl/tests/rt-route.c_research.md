# Research: sources/bpf-next/tools/net/ynl/tests/rt-route.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/rt-route.c`
- Purpose: dump test for route entries, verifying expected connected IPv4/IPv6 routes exist.
- Important symbols: `rt_route_print()`, checks on `_hdr.rtm_table`, `_len.dst`, `_len.gateway`, and generated request/dump helpers.
- Dependencies: `ynl.h`, `<arpa/inet.h>`, `<net/if.h>`, generated `rt-route-user.h`.
- Integration role: validates binary route destination parsing and route message header handling for dump replies.
- Risks/study notes: ignores `RT_TABLE_LOCAL`; expected prefixes are hard-coded to match wrapper setup. It does not validate gateway semantics beyond printable formatting.
