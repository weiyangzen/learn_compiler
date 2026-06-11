# Research: sources/bpf-next/net/ipv6/ndisc.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/ndisc.c`
Purpose: full IPv6 Neighbor Discovery implementation, including neighbor table operations, NS/NA/RS/RA/Redirect send/receive paths, option parsing, router discovery, proxy NDP hooks, per-net control socket setup, notifier handling, and sysctl integration.

Important symbols/configuration: global `nd_tbl` defines the IPv6 neighbor table; option parsing centers on `ndisc_parse_options`; send helpers include `ndisc_send_na/ns/rs/redirect` and `ndisc_send_skb`; receive dispatcher `ndisc_rcv` fans into `ndisc_recv_ns`, `ndisc_recv_na`, `ndisc_recv_rs`, `ndisc_router_discovery`, `ndisc_redirect_rcv`; table constructors `ndisc_constructor`, `pndisc_constructor/destructor`; config-sensitive behavior reads many `idev->cnf.*` flags such as `accept_ra_*`, `proxy_ndp`, `drop_unsolicited_na`, `suppress_frag_ndisc`, `ndisc_notify`, `accept_untracked_na`.

Dependencies: IPv6 core routing/address config, neighbor cache core, rtnetlink/procfs/sysctl, netfilter hooks for transmit, ICMPv6 utilities, multicast membership helpers (`ipv6_dev_mc_inc/dec`), and optional config blocks like route info or node type support.

Integration role: this is the control-plane backbone for IPv6 on-link reachability and router learning. It ties device events, address configuration, neighbor cache updates, and ICMPv6 message generation/validation together.

Risks: very stateful and policy-rich; subtle behavior changes are gated by per-device sysctls and compile-time options; receive paths mix cache mutation, DAD handling, proxy logic, and route installation, so validation bugs can become security issues; RA handling updates routing metrics, MTU, timers, and exports user options via netlink.

Study notes: first read `ndisc_parse_options` and `ndisc_rcv`; then inspect each receive handler separately. For transmit, `ndisc_alloc_skb` plus `ndisc_send_skb` are the common substrate. `nd_tbl` and constructors explain how neighbor entries are specialized for multicast, loopback, noarp, and proxy cases.
