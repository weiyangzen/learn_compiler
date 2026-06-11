# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/util.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/util.h`
- Purpose: shared inline helpers and worker abstraction definition.
- Important symbols/integration: `struct mt76_worker`, state bits `MT76_WORKER_SCHEDULED/RUNNING`, WCID mask helpers, `mt76_skb_set_moredata`, and inline worker lifecycle helpers (`setup/schedule/disable/enable/teardown`). Risks/study notes: worker scheduling intentionally coalesces repeated wakeups; parked workers have state zeroed, which matters for callers assuming edge-triggered scheduling.
