# Research: sources/bpf-next/net/ipv4/netfilter/nf_reject_ipv4.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netfilter/nf_reject_ipv4.c`
- Purpose: shared IPv4 reject implementation for Netfilter, generating TCP RSTs or ICMP unreachable replies from an offending packet.
- Important symbols: `nf_reject_iphdr_validate()` sanity-checks IPv4 headers; `nf_reject_skb_v4_tcp_reset()` and `nf_reject_skb_v4_unreach()` build standalone reply skbs; `nf_send_reset()` and `nf_send_unreach()` actively emit those responses; `nf_reject_ip_tcphdr_get()` rejects fragments, non-TCP, inbound RSTs, and bad checksums; `nf_reject_iphdr_put()` and `nf_reject_ip_tcphdr_put()` synthesize reply headers.
- Dependencies/configuration: uses routing (`nf_ip_route`, `ip_route_me_harder`), checksum helpers, conntrack attachment/closing state, bridge-netfilter special casing, and exported helpers in `<net/netfilter/ipv4/nf_reject.h>`.
- Integration role: reusable core for iptables/nftables reject actions. `nft_reject_ipv4.c` is a thin expression wrapper around these exports.
- Risks: rejects fragments conservatively; ICMP generation avoids ICMP-unreach-to-ICMP-unreach loops; bridge path rewrites L2 headers manually and depends on original bridge metadata; checksum validation failures suppress responses.
- Study notes: distinguish “build an skb” helpers from “send now” helpers. The bridged traffic branch in `nf_send_reset()` is easy to miss but important for correct source MAC behavior.
