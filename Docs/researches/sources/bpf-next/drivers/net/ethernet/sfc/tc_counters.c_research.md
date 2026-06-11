# Research: sources/bpf-next/drivers/net/ethernet/sfc/tc_counters.c

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tc_counters.c`
- Purpose: manages MAE hardware counters, cookie-to-counter mappings, streamed counter RX handling, and side effects such as neighbour refresh for encapsulation users.
- Important symbols: `counter_id_ht` maps TC cookie to `efx_tc_counter_index`; `counter_ht` maps firmware counter ids to live counters. Allocation/release is via `efx_tc_flower_allocate_counter()` / `efx_tc_flower_release_counter()`. `efx_tc_rx()` parses special counter packets on a dedicated channel.
- Dependencies: MAE interfaces (`efx_mae_allocate/free/start/stop_counters`), counter format macros in `mae_counter_format.h`, RX queue/channel infrastructure, and encap action structures (`act->encap_md`).
- Integration role: supplies counter objects to flower and conntrack code, updates them asynchronously from hardware packets, and pokes neighbour tables when encapsulated traffic shows recent use.
- Risks: correctness depends on RCU plus generation counters. Old in-flight updates for reused firmware ids are filtered by signed generation comparison, but teardown comments explicitly note limits. Counter destroy/free paths assume users lists are empty and flush pending work.
- Study notes: version 1 packets are AR-only; version 2 carries AR/CT/OR via a packetiser header. CT counters are treated specially as “last used” markers rather than byte accumulators.
