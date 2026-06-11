# Research: sources/bpf-next/net/netfilter/nft_xfrm.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/nft_xfrm.c`
- Purpose: nftables `xfrm` expression that reads IPSec/XFRM state properties into nft registers.
- Key symbols: `struct nft_xfrm`, `nft_xfrm_get_init()`, `xfrm_state_addr_ok()`, separate inbound (`sec_path`) and outbound (`dst->xfrm` chain) evaluation.
- Dependencies: `xfrm_state`, `sec_path`, `xfrm_dst`, nft register store parsing, hook validation by policy direction.
- Integration role: supports IPv4/IPv6/INET families and extracts SPI, reqid, and tunnel/beet/IPTFS addresses for rules.
- Risks/study notes: address keys are only valid for matching family plus BEET/TUNNEL/IPTFS modes; unsupported state depth or missing transform path yields `NFT_BREAK`, not drop.
