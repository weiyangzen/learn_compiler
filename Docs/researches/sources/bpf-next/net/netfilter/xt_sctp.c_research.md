# Research: sources/bpf-next/net/netfilter/xt_sctp.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_sctp.c`
- Purpose: `sctp` match for SCTP source/destination ports and chunk-type/flag predicates.
- Key symbols: `match_packet()` iterates SCTP chunks and supports `SCTP_CHUNK_MATCH_ALL`, `ANY`, and `ONLY`; `match_flags()` applies per-chunk flag masks; `sctp_mt()` combines these with `SCCHECK`.
- Dependencies/integration: protocol-locked to `IPPROTO_SCTP` for IPv4/IPv6; runtime chunk parsing reads directly from skb payload.
- Risks/study notes: malformed chunk headers set `hotdrop`; `chunkmap` semantics are subtle, especially `ALL` mode, which clears bits in a local copy until all requested chunk types have been seen.
