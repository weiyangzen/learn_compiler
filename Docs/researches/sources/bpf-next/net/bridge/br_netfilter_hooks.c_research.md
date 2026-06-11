# Research: sources/bpf-next/net/bridge/br_netfilter_hooks.c

Source group: `group-004039-c688d41d812b`
Grouped report: `Docs/researches/groups/group-004039-c688d41d812b_research.md`

## `sources/bpf-next/net/bridge/br_netfilter_hooks.c`
- Purpose: bridge/netfilter glue for IPv4, IPv6, and ARP. It translates bridged frames into L3 netfilter hook invocations, restores bridge context afterwards, and handles special cases like DNAT, encapsulation, fragmentation, and conntrack interaction.
- Important symbols/config:
  - Per-netns config `struct brnf_net`: `call_iptables`, `call_ip6tables`, `call_arptables`, `filter_vlan_tagged`, `filter_pppoe_tagged`, `pass_vlan_indev`.
  - Protocol detection helpers: `IS_IP`, `IS_IPV6`, `IS_ARP`, VLAN/PPPoE variants, `nf_bridge_encap_header_len()`.
  - PRE_ROUTING bridge entry: `br_nf_pre_routing()`, plus common prep in `setup_pre_routing()`.
  - Finish paths after L3 hooks: `br_nf_pre_routing_finish()`, `br_nf_pre_routing_finish_bridge()`, and slow bridged-DNAT recovery `br_nf_pre_routing_finish_bridge_slow()`.
  - FORWARD/POST_ROUTING paths: `br_nf_forward()`, `br_nf_forward_ip()`, `br_nf_forward_arp()`, `br_nf_post_routing()`.
  - Fragment/XMIT path: `br_nf_dev_queue_xmit()`, `br_nf_ip_fragment()`, `br_nf_push_frag_xmit()`.
  - Hook orchestration: `br_nf_hook_thresh()` resumes PF_BRIDGE hooks after detouring through PF_INET/PF_INET6/PF_ARP.
- Dependencies visible here:
  - `br_private.h` and `net/netfilter/br_netfilter.h` for bridge-private netfilter state.
  - IPv4/IPv6 validators (`br_validate_ipv4()` locally, `br_validate_ipv6()` from companion file).
  - Netfilter core, conntrack hook indirection, neighbour output, route lookups, VLAN and PPPoE parsing.
  - Hooks are registered lazily per netns on bridge-master device registration via notifier.
- Integration role:
  - This is the bridge firewall compatibility layer: bridged L2 traffic can traverse iptables/ip6tables/arptables as if it were routed traffic, while still returning to bridge forwarding when appropriate.
  - It preserves enough physical-device metadata in `nf_bridge_info` so physdev-style policies and later bridge forwarding remain possible.
- Risks/hot spots:
  - Header pull/push symmetry is critical; encapsulation bugs would corrupt MAC/network header layout.
  - DNAT handling depends on route lookup and device comparison to decide “still bridged” vs “must route”.
  - Fragmentation path uses per-CPU scratch state guarded by `local_lock`; mistakes here could corrupt concurrent fragment transmit metadata.
  - The conntrack workaround in `br_nf_local_in()` is specialized and safety-sensitive for multicast/broadcast clones.
- Study notes:
  - The core mental model is “temporarily masquerade a bridged frame as L3 input/output, then reconstruct bridge context”.
  - `nf_bridge_info` is the state carrier worth tracking through the file: original encapsulation, physical in/out device, DNAT flags, stored addresses, frag size.
