# Research: sources/bpf-next/net/netfilter/nft_osf.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_osf.c`
Purpose: passive OS fingerprint expression for IPv4 TCP SYN packets, returning a genre or `genre:version` string into a destination register. Important symbols are `nft_osf_eval()`, `nf_osf_find()`, TTL mode/flags parsing, and hook validation restricted to IPv4/inet ingress-ish contexts. Dependencies/integration: depends on nfnetlink OS fingerprint data (`nf_osf_fingers`), TCP/IP header access, and fixed-size string register storage. Risks/study notes: non-IPv4, non-TCP, fragmented, or non-SYN traffic breaks early; dump uses raw `nla_put_u32` for flags, so format consistency with init is worth checking when studying ABI details.
