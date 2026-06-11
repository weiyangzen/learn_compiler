# Research: sources/bpf-next/net/batman-adv/multicast_forw.c

Source group: `group-004028-e0d4d96debae`
Grouped report: `Docs/researches/groups/group-004028-e0d4d96debae_research.md`

## `sources/bpf-next/net/batman-adv/multicast_forw.c`
- Purpose: implements the batman-adv multicast packet format with tracker TVLVs, including local encapsulation, destination list packing, next-hop partitioning, and forwarding/decapsulation behavior.
- Important symbols: `batadv_mcast_forw_push()` builds a multicast header plus tracker TVLV onto an outgoing skb; `batadv_mcast_forw_packet()` parses a received or locally built multicast packet, splits destinations by next hop, unicasts per next hop, and decides whether the local node should decapsulate the payload.
- Data format mechanics: header sizing is computed by `batadv_mcast_forw_packet_hdrlen()`. Destination MACs are pushed from TT/want-all lists, with 2-byte padding required for even destination counts. `batadv_mcast_forw_push_adjust_padding()` fixes estimate-vs-actual parity mismatches after BLA filtering and dedup side effects.
- Routing integration: per-destination next hops come from `batadv_orig_to_router()`. `batadv_mcast_forw_scrub_dests()` zeroes destinations not belonging to the current next hop in a copy, while removing current-hop destinations from the original skb to avoid duplicate sends.
- Packet shrinking: `batadv_mcast_forw_shrink_tracker()` compacts zeroed destination slots and rewrites tracker length, TVLV length, and multicast header `tvlv_len`; this keeps forwarded copies structurally valid after destination partitioning.
- Dependencies/integration: used by `multicast.c` for optimized mode selection and by mesh TX when `BATADV_FORW_MCAST` is chosen. Depends on TT lookups, BLA gateway suppression, originator routing, and unicast send primitives.
- Risks: this file does low-level skb head manipulation and in-place memmoves; correctness depends on linearized TVLV regions and accurate header offsets. Duplicate destinations are not obviously deduplicated here, so correctness depends on upstream list/counter semantics. Failure to keep padding/header math consistent would corrupt packet parsing on receivers.
- Study notes: trace `batadv_mcast_forw_push_tvlvs()` and `batadv_mcast_forw_packet()` together; they are the encode/decode halves of the same on-wire tracker representation.
