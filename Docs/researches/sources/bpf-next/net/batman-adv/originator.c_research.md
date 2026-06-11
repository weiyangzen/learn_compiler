# Research: sources/bpf-next/net/batman-adv/originator.c

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/originator.c`
- Purpose: manages originator nodes, per-originator/per-neighbor/per-interface/VLAN subobjects, hash storage, route-neighbor selection helpers, purge workers, and netlink dump integration for originator and neighbor views.
- Important symbols: `batadv_orig_hash_find()` is the core lookup; `batadv_orig_node_new()` initializes a new originator with multicast defaults, fragment buffers, TT/DAT state, and an untagged VLAN object; `batadv_orig_to_router()` resolves the current next-hop neighbor for an originator address.
- Lifetime/concurrency: nearly every object is RCU-visible and `kref`-managed (`orig_node`, `neigh_node`, `hardif_neigh`, `orig_ifinfo`, `neigh_ifinfo`, `orig_node_vlan`). Release paths often unlink from hlist under spinlock and defer free with `kfree_rcu()` or `call_rcu()`.
- Purge logic: `batadv_purge_orig_ref()` iterates the hash, purges stale originators and subordinate structures, removes timed-out originators from gateway and TT state, and triggers gateway election. `batadv_purge_orig_node()` recomputes best routes after neighbor/ifinfo changes using algorithm callbacks.
- Routing integration: best-neighbor selection delegates to algorithm ops (`bao->neigh.cmp`), while per-interface route updates call `batadv_update_route()`. Hard-interface neighbor creation optionally invokes algorithm-specific `hardif_init`.
- Dependencies/integration: tied to hard-interface state, TT global deletion, fragmentation cleanup, DAT initialization, gateway tracking/election, multicast purge callbacks, routing algorithm hooks, and netlink dump functions. `batadv_hardif_neigh_dump()` and `batadv_orig_dump()` use `netlink.c` helpers to resolve mesh/hardif context.
- Risks: locking is distributed across several per-object locks, with list traversal under RCU and mutation under BH-disabled spinlocks. Purge paths can cascade into routing, TT, fragment, gateway, and multicast cleanup, making ordering important. `batadv_compare_eth(orig_node, data)` in `batadv_orig_hash_find()` relies on MAC-at-struct-start layout knowledge.
- Study notes: understand the object graph first: `orig_node` owns neighbor list, per-VLAN list, and per-outgoing-interface info; neighbors additionally point to shared `hardif_neigh` objects. Then follow purge and route recomputation to see how stale topology is cleaned up.
