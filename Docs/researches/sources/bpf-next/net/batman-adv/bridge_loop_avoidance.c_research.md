# Research: sources/bpf-next/net/batman-adv/bridge_loop_avoidance.c

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/bridge_loop_avoidance.c`
- Purpose: implements BLA by tracking backbone gateways and per-client claims, exchanging control information via ARP-encoded claim frames, suppressing duplicate LAN traffic, and reporting loops.
- Important symbols/config: claim/backbone hash helpers (`batadv_claim_hash_find`, `batadv_backbone_hash_find`), claim mutation (`batadv_bla_add_claim`, `batadv_bla_del_claim`), frame parser/handlers (`batadv_bla_process_claim`, `batadv_handle_claim/unclaim/announce/request`), periodic maintenance (`batadv_bla_periodic_work`), data-path gates (`batadv_bla_rx`, `batadv_bla_tx`), netlink dumps, and timers/constants such as `BATADV_BLA_*`.
- Dependencies/integration: tightly coupled to `hash.*`, `hard-interface`, `originator`, translation table deletion, VLAN parsing, workqueues, uevents, and DAT via `batadv_bla_check_claim`; it sits on both ingress and egress hot paths and also exposes state over generic netlink.
- Risks: concurrency is intricate: RCU list walks, per-bucket locks, per-claim/backbone locks, and `kref` lifetimes all interact; request synchronization temporarily blocks multicast/broadcast forwarding; VLAN/QinQ parsing intentionally drops deeper encapsulated claim traffic; some fields are updated while iterating RCU-protected structures and require careful lock expectations.
- Study notes: follow the lifecycle `batadv_bla_init -> tx/rx claim processing -> periodic announce/purge -> netlink dump`; the CRC model is simple XOR of per-claim `crc16()` values, so ownership changes directly alter synchronization behavior.
