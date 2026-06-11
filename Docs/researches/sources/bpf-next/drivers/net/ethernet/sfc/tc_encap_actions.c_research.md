# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_encap_actions.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_encap_actions.c`
- Purpose: offloaded tunnel-encapsulation metadata management, neighbour binding/tracking, tunnel header synthesis, and live updates when neighbour state changes.
- Important symbols: `efx_bind_neigh()` resolves route/neighbour and interns a `struct efx_neigh_binder`; `efx_gen_encap_header()` builds Ethernet/IP/UDP/VXLAN/Geneve headers; `efx_tc_flower_create_encap_md()` allocates shared encap metadata; `efx_neigh_event()` reacts to `NETEVENT_NEIGH_UPDATE`.
- Dependencies: TC tunnel-key actions, routing/neighbour APIs, VXLAN/Geneve headers, MAE encap programming calls, and representor / m-port helpers from other TC code.
- Integration role: multiple rules/action-sets can share one encap object keyed by tunnel parameters; that object is linked to one neighbour binder so link-layer changes can force MAE header/rule updates or fallback behavior.
- Risks: support is deliberately narrow: only supported tunnel device types, no Geneve options, and device must map to a switch-visible egress m-port. Unregister of an egress device marks neighbour binders as dying and can force action fallback. Lifetime/refcount/RCU interplay is dense.
- Study notes: `efx_tc_update_encap()` first redirects dependent rules to fallback before rewriting encap metadata, then re-enables rule use if the new neighbour/header is valid. That two-phase update is central to avoiding transient bad encapsulation.
