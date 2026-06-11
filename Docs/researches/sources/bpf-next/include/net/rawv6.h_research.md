# Research: sources/bpf-next/include/net/rawv6.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/rawv6.h`
- Purpose: IPv6 counterpart helpers/prototypes for raw sockets.
- Important symbols: `raw_v6_hashinfo`, `raw_v6_match`, `raw6_icmp_error`, `raw6_local_deliver`, `rawv6_rcv`, optional Mobility Header filter registration.
- Dependencies: `protocol.h`, `raw.h`, IPv6/MIP6 config options.
- Integration role: supports IPv6 raw-socket demux and ICMPv6 error delivery while reusing the shared raw hash infrastructure.
- Risks/study notes: optional MIP6 filter hooks mean the raw receive path can be extended by a single registered filter pair; actual concurrency rules are not visible here.
