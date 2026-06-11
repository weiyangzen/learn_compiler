# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/tx.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/tx.c`
- Purpose: wl1251 transmit path, including queue occupancy checks, firmware TX header construction, double-buffer writes, completion processing, and mac80211 status return.
- Important symbols/config: `wl1251_tx_frame()` is the per-packet engine; `wl1251_tx_fill_hdr()` fills `struct tx_double_buffer_desc`; `wl1251_tx_send_packet()` handles TKIP IV insertion and 4-byte alignment; `wl1251_tx_complete()` drains the firmware completion ring and wakes stopped queues when space returns.
- Dependencies/integration: depends on `wl->data_path`, TX descriptor/result ABI from `tx.h`, interrupt bits from `reg.h`, ELP wake/sleep from `ps.c`, and mac80211 TX status APIs.
- Risks/study notes: queue occupancy is inferred from modulo counters and assumes the firmware’s `data_out_count` semantics. `wl1251_tx_parse_status()` uses a static buffer, safe only because it is used for debug formatting under driver serialization. The alignment/TKIP rewrite logic mutates SKBs in place and is a key place to inspect for header-space regressions.
