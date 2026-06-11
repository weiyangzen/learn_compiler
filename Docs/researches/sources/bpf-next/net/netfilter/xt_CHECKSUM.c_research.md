# Research: sources/bpf-next/net/netfilter/xt_CHECKSUM.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_CHECKSUM.c`
- Purpose: `CHECKSUM` target that forces checksum completion for eligible packets.
- Key symbols: `checksum_tg()`, `checksum_tg_check()`, IPv4 and optional IPv6 target registrations in `mangle`.
- Dependencies: skb checksum offload state (`CHECKSUM_PARTIAL`), `skb_checksum_help`, iptables entry metadata for protocol checks.
- Integration role: designed for OUTPUT/mangle-style use where software should fill transport checksums before transmission.
- Risks/study notes: checkentry explicitly warns the feature should generally be avoided; target itself does not enforce UDP-only usage, only warns when the rule is broader.
