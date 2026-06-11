# Research: sources/bpf-next/net/netfilter/xt_multiport.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_multiport.c`
- Purpose: `multiport` match for small sets/ranges of TCP/UDP/UDPLite/SCTP/DCCP ports.
- Key symbols: `ports_match_v1()` handles exact ports and encoded ranges using `pflags[]`; `multiport_valid_ranges()` validates the range encoding; `check()` constrains supported protocols and flags.
- Dependencies/integration: IPv4/IPv6 checkentry reads protocol from base rule metadata (`ipt_ip` / `ip6t_ip6`), then runtime parsing just grabs first two port fields from transport header.
- Risks/study notes: rule encoding is compact but tricky: a range consumes two entries and only the first has `pflags[i]` set. Fragmented or truncated packets hotdrop or fail.
