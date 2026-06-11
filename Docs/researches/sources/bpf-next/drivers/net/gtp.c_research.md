# Research: sources/bpf-next/drivers/net/gtp.c

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/gtp.c`
- Purpose: GTP/GTP-U tunnel driver implementing dataplane encapsulation/decapsulation plus a generic-netlink control plane for PDP context management and echo handling.
- Important symbols: `struct pdp_ctx`, `struct gtp_dev`, `gtp0_pdp_find()/gtp1_pdp_find()`, `ipv4_pdp_find()/ipv6_pdp_find()`, `gtp0_udp_encap_recv()`, `gtp1u_udp_encap_recv()`, `gtp_rx()`, `gtp_build_skb_ip4()/gtp_build_skb_ip6()`, `gtp_encap_enable()`, `gtp_genl_new_pdp()/del/get/dump`, `gtp_genl_send_echo_req()`.
- Dependencies/config: uses UDP tunnel encapsulation, rtnl link ops, per-netns state, IPv4/IPv6 routing, ICMP/ICMPv6 PMTU signaling, and generic netlink family `"gtp"`. Sockets may be created by the kernel (`IFLA_GTP_CREATE_SOCKETS`) or borrowed from userspace fds (`IFLA_GTP_FD0/FD1`).
- Integration role: rtnl kind `"gtp"` creates the netdev; generic netlink commands manipulate PDP contexts keyed by MS address and GTP identifiers. TX resolves a PDP context from inner subscriber address, then emits GTPv0 or GTPv1-U over IPv4 or IPv6 outer transport.
- Risks/study notes: PDP tables are split across hash buckets by TEI/TID and MS address and updated under RCU, so deletion/update ordering matters. IPv6 PDP matching intentionally compares only the upper 64 bits of the address, reflecting the 3GPP /64 prefix model. Echo request/response support is effectively IPv4-only in this file; AF_INET6 branches mostly reject. The fd-based socket takeover path validates socket type/family and installs `encap_destroy`, so ownership/lifetime of reused sockets is a key area to study.
