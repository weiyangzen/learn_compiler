# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/util.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/util.c`
- Purpose: small shared helpers for polling, WCID bitmap allocation, RSSI aggregation, and the generic worker-thread main loop.
- Important symbols/integration: `__mt76_poll`, `____mt76_poll_msec`, `mt76_wcid_alloc`, `mt76_get_min_avg_rssi`, `__mt76_worker_fn`; these support bus code, station accounting, and the worker API in `util.h`. Risks/study notes: polling helpers are busy/sleep loops around `__mt76_rr`, and `mt76_get_min_avg_rssi` mutates `inactive_count` while reading RSSI, so it is both a query and aging operation.
