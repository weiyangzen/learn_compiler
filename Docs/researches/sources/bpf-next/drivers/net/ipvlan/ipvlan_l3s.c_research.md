# Research: sources/bpf-next/drivers/net/ipvlan/ipvlan_l3s.c

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/ipvlan/ipvlan_l3s.c`
- Purpose: L3S-specific support that integrates ipvlan with netfilter and l3mdev receive handling so L3S traffic is accounted and routed through the slave device context.
- Important symbols: `ipvlan_skb_to_addr()` maps skb to an `ipvl_addr`; `ipvlan_l3_rcv()` re-routes IPv4/IPv6 packets into the selected slave; `ipvlan_nf_input()` rewrites `skb->dev`/`skb_iif` and updates RX stats; `ipvlan_l3s_register()` / `_unregister()` attach or detach L3S behavior.
- Dependencies/config: depends on `ipvlan_get_L3_hdr()` and `ipvlan_addr_lookup()` from core, per-net namespace storage via `register_pernet_subsys()`, and NF hooks for `NF_INET_LOCAL_IN`; IPv6 logic is conditional on `CONFIG_IPV6`.
- Integration role: activated only when a port enters `IPVLAN_MODE_L3S`; `ipvlan_main.c` calls registration on mode transition and migration helpers when the lower device moves netns.
- Risks: per-net hook refcounting must stay balanced, especially on netns exit or mode changes; incorrect route/input reattachment would produce wrong interface attribution or bypass expected local delivery semantics.
- Study notes: read this together with `ipvlan_set_port_mode()` in `ipvlan_main.c`; the core design is “shared core datapath plus L3S-specific receive accounting hooks.”
