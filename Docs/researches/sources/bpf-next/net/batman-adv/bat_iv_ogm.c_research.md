# Research: sources/bpf-next/net/batman-adv/bat_iv_ogm.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_iv_ogm.c`
- Purpose: BATMAN_IV implementation: OGM generation, aggregation, forwarding, duplicate protection, bidirectional-link metric calculation, originator/neighbor updates, and netlink dumps.
- Important symbols: `batadv_batman_iv` algorithm ops; interface lifecycle callbacks (`batadv_iv_ogm_iface_enable/disable/update_mac/primary_iface_set`); queueing/aggregation via `batadv_forw_packet`; receive path `batadv_iv_ogm_receive()` -> `batadv_iv_ogm_process()` -> per-outif processing; metric helpers like `batadv_iv_ogm_calc_tq()` and `batadv_iv_ogm_update_seqnos()`.
- Dependencies: broad integration with originator tables, neighbor ifinfo, routing updates, gateway selection, translation tables, TVLVs, hard-interface iteration, and management packet receive registration.
- Integration role: full legacy BATMAN_IV routing backend plugged into the generic algorithm registry and packet dispatch tables.
- Risks: very concurrency-heavy: RCU + spinlocks + mutexes + delayed work + refcounts; duplicate-window and bidirectional-link logic is stateful and easy to regress; aggregation correctness depends on timing, MTU, direct-link semantics, and queue ownership.
- Study notes: read in layers: interface setup/scheduling, send aggregation, receive validation, metric/originator updates, then dump/gateway helpers. `BATADV_IF_DEFAULT` marks internal-table processing distinct from per-egress forwarding.
