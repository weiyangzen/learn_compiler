# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/core.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/core.c`
- Purpose: basic readiness/polling helpers specific to the older `mt7601u` driver.
- Important symbols/integration: `mt7601u_wait_asic_ready`, `mt76_poll`, and `mt76_poll_msec`; they wrap register polling with device-removal awareness and logging. Risks/study notes: unlike generic mt76 helpers, these emit device-specific timeout errors and depend on `MT7601U_STATE_REMOVED`.
