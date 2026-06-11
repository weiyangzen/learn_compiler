# Research: sources/bpf-next/net/ipv4/netfilter/nft_reject_ipv4.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nft_reject_ipv4.c`
- Purpose: nftables IPv4 `reject` expression wrapper around shared reject primitives.
- Important symbols: `nft_reject_ipv4_eval()` dispatches on `struct nft_reject.type` to `nf_send_unreach()` or `nf_send_reset()` and then forces verdict `NF_DROP`; expression ops delegate init/dump/validate to generic reject helpers.
- Dependencies/configuration: depends on generic reject metadata/policy from `nft_reject.h` and shared IPv4 send helpers from `nf_reject.h`.
- Integration role: registers nftables expression `reject` for `NFPROTO_IPV4`.
- Risks: unsupported reject types are silently ignored in the switch and still drop the packet; actual send behavior inherits all constraints from `nf_reject_ipv4.c`.
- Study notes: very thin file; most behavior lives in the shared reject core and generic nft reject parser.
