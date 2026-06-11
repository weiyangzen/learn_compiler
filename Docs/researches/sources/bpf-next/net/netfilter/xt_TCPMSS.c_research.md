# Research: sources/bpf-next/net/netfilter/xt_TCPMSS.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_TCPMSS.c`
- Purpose: `TCPMSS` target rewriting or appending TCP MSS option, including PMTU clamp mode.
- Key symbols: `tcpmss_mangle_packet()`, reverse-route MTU lookup via `nf_route`, IPv4/IPv6 wrappers updating outer length fields, SYN-match validators.
- Dependencies: TCP option parsing, writable/expandable skb handling, checksum repair helpers, iptables entry match iteration via `xt_ematch_foreach`.
- Integration role: TCP SYN-only header mangler used to avoid PMTU blackholes or cap MSS.
- Risks/study notes: never increases existing MSS; appends MSS only when no payload follows header and TCP option space remains; PMTU clamp only allowed on forward/output/postrouting hooks.
