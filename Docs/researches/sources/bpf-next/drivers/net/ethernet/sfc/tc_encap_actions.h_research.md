# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_encap_actions.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_encap_actions.h`
- Purpose: declarations and data structures for neighbour-bound encapsulation offload.
- Important symbols: `struct efx_neigh_binder` tracks netns, resolved L2 address, TTL, egress device, validity, users, and work item; `struct efx_tc_encap_action` stores tunnel key, synthesized header, target m-port, neighbour link, users, refcount, and firmware id.
- Dependencies: `tc_tunnel_key.h`, `refcount.h`, and `net_driver.h`.
- Integration role: defines the shared objects used by flower action-set code, counter refresh work, and netevent/netdev unregister paths.
- Risks: non-SR-IOV builds only get a stub `efx_tc_netevent_event()`. Callers must not assume encap APIs exist unless similarly gated.
- Study notes: `EFX_TC_MAX_ENCAP_HDR` is a driver-chosen limit rather than a protocol ABI guarantee; hardware currently allows 126 bytes per comment.
