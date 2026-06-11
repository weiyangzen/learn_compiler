# Research: sources/bpf-next/net/batman-adv/multicast.c

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/multicast.c`
- Purpose: owns multicast optimization state: local multicast listener announcements (MLAs), multicast capability/interest flags learned from TVLVs, periodic recomputation, forwarding-mode selection, and netlink dump support for per-originator multicast flags.
- Important symbols: `batadv_mcast_mla_flags_get()` derives local advertised state from bridge presence, querier/router visibility, and MTU capability; `__batadv_mcast_mla_update()` rebuilds local multicast listener TT state; `batadv_mcast_forw_mode()` chooses `BCAST`, `UCASTS`, `MCAST`, or `NONE` for outgoing multicast frames.
- Forwarding decision logic: checks protocol-specific snoopability and routability (`*_check_ipv4/ipv6()`), counts interested receivers via TT and multiple “want all” counters/lists, and falls back to flooding for unsnoopables or when optimized packet format/fanout is unsuitable.
- State propagation: `batadv_mcast_tvlv_ogm_handler()` decodes multicast TVLV flags from originators and updates counters plus RCU lists like `want_all_ipv4_list`, `want_all_rtr4_list`, etc. `batadv_mcast_tvlv_flags_get()` normalizes disabled/legacy cases into conservative want-all behavior.
- Dependencies/integration: bridges (`br_multicast_*` APIs), IPv4/IPv6 IGMP/MLD parsing, TT local/global storage, TVLV registration, workqueue scheduling, originator capability bits, and mesh netlink reporting via `batadv_mcast_mesh_info_put()` / `batadv_mcast_flags_dump()`.
- Configuration: much of the file is behind `CONFIG_BATMAN_ADV_MCAST`; IPv6-specific pieces also gate on `CONFIG_IPV6` or `CONFIG_IPV6_MROUTE`, and bridge querier warnings depend on `CONFIG_BRIDGE_IGMP_SNOOPING`.
- Risks: many list/counter transitions rely on holding `orig->mcast_handler_lock` plus `want_lists_lock`; this is subtle stateful code. Local MLA updates mutate TT state under `mla_lock`, but collection happens before the lock, so stale topology snapshots are possible by design. Error paths often convert parse/allocation failures into drops or flooding decisions, which matters for debugging behavior under memory pressure.
- Study notes: read this together with `multicast_forw.c`; this file decides who should receive multicast and tracks distributed capability, while `multicast_forw.c` implements the packet format and forwarding mechanics.
