# Research: sources/bpf-next/net/batman-adv/bat_v_ogm.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_v_ogm.c`
- Purpose: BATMAN_V OGMv2 engine: originator creation, periodic self-OGM emission, per-interface aggregation queues, route metric update, forwarding, and packet receive handling.
- Important symbols: `batadv_v_ogm_orig_get()`, timer helpers, aggregation queue helpers (`batadv_v_ogm_queue_on_if()`, `batadv_v_ogm_aggr_send()`), periodic sender `batadv_v_ogm_send_meshif()`, RX path `batadv_v_ogm_packet_recv()` -> `batadv_v_ogm_process()`, metric/route logic `batadv_v_ogm_metric_update()` and `batadv_v_ogm_route_update()`.
- Dependencies: uses TVLV container append/process, translation-table commit, hard-interface suppression checks, neighbor/originator ifinfo, and throughput metrics from ELP-maintained state.
- Integration role: data-plane control engine for BATMAN_V routing announcements and forwarding.
- Risks: aggregation queue is per-interface and lock-protected; sequence-window protection and last-forwarded tracking must prevent loops/duplication; forwarding decisions combine link throughput, path throughput, hop penalties, and neighbor selection, so stale ifinfo can misroute.
- Study notes: compared with BATMAN_IV, BATMAN_V has simpler packet semantics but stronger dependence on ELP-derived throughput. Read send path, then metric update, then forwarding rules.
