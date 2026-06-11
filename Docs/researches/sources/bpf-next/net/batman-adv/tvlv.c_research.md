# Research: sources/bpf-next/net/batman-adv/tvlv.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/batman-adv/tvlv.c`
- Purpose: Implements batman-adv TVLV lifecycle, including registration/unregistration of outbound OGM-attached TVLV containers, registration of inbound handlers, parsing of incoming TVLV streams, and unicast TVLV packet emission.
- Important symbols: `batadv_tvlv_container_register/unregister`, `batadv_tvlv_container_ogm_append`, `batadv_tvlv_containers_process`, `batadv_tvlv_handler_register/unregister`, `batadv_tvlv_unicast_send`; internal helpers use `kref`, `RCU`, `spin_lock_bh`, and `struct batadv_tvlv_hdr`.
- Dependencies: `batadv_priv->tvlv` lists/locks from `types.h`; packet layouts from `uapi/linux/batadv_packet.h`; routing lookup via `batadv_orig_hash_find`; egress via `batadv_send_skb_to_orig`.
- Integration role: This is the dispatch/mux layer for batman-adv extension payloads. Outbound OGM assembly copies all registered containers into the packet buffer; inbound OGM/unicast/mcast traffic is parsed and dispatched to a matching `(type, version)` handler.
- Risks: Handler lookup uses RCU plus refcounts correctly, but `tvlv_handler->flags` is mutated during OGM processing without obvious locking, so correctness depends on expected execution context. `batadv_tvlv_realloc_packet_buff()` always reallocates instead of resizing in place, so callers must preserve only `packet_min_len`. Malformed TVLV streams stop parsing on truncated element length.
- Study notes: The double `put()` after list removal is intentional: one ref for lookup/list access and one persistent list ownership ref. OGM handlers can opt into “called even if missing” semantics via `BATADV_TVLV_HANDLER_OGM_CIFNOTFND`, implemented by the post-parse scan resetting `BATADV_TVLV_HANDLER_OGM_CALLED`.
