# Research: sources/bpf-next/net/netfilter/nf_conntrack_irc.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_irc.c`
- Purpose: IRC DCC helper that scans client-to-server IRC messages for DCC commands and creates related TCP expectations for direct client connections.
- Important symbols/config: module params `ports[]`, `max_dcc_channels`, `dcc_timeout`; DCC parser `parse_dcc`; main helper callback `help`; NAT rewrite hook `nf_nat_irc_hook`; helper array `irc[MAX_PORTS]`; search bounds `MAX_SEARCH_SIZE`.
- Dependencies: TCP payload inspection via `skb_header_pointer`, conntrack expectation APIs, optional NAT hook callback, and IPv4 header access through `ip_hdr(skb)`.
- Integration role: registers one helper per configured IRC port using `nf_ct_helper_init`, then watches outbound `PRIVMSG` payloads for `\1DCC ...` commands to open future related flows.
- Risks: IPv4-specific logic (`__be32` addresses and `ip_hdr`) means no IPv6 support here; one global scratch buffer guarded by `irc_buffer_lock` serializes parsing; parser trusts newline-terminated numeric address/port fields and only inspects up to 4095 payload bytes.
- Study notes: the core path is `help` -> locate `PRIVMSG` -> match one of `dccprotos[]` -> `parse_dcc` -> `nf_ct_expect_init`; forged-command mitigation is the explicit address check against either the sender or NAT-translated peer address.
