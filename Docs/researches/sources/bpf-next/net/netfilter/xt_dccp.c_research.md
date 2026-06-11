# Research: sources/bpf-next/net/netfilter/xt_dccp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_dccp.c`
- Purpose: `dccp` match for DCCP source/destination port ranges, packet types, and option presence.
- Key symbols: `dccp_find_option()` walks variable-length DCCP options using a global scratch buffer `dccp_optbuf` protected by `dccp_buflock`; `dccp_mt()` combines checks through `DCCHECK`.
- Dependencies/integration: parses `struct dccp_hdr` from skb payload; registers IPv4/IPv6 matches locked to `IPPROTO_DCCP`.
- Risks/study notes: module emits a one-time deprecation warning for removal in 2027; malformed/truncated headers set `hotdrop`; global option buffer plus spinlock is a notable legacy design choice.
