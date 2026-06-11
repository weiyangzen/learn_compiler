# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/xmit.c

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/xmit.c`
Purpose: core ath9k TX engine: queue scheduling, DMA descriptor preparation, aggregation/retry/BlockAck bookkeeping, completion handling, and beacon/CAB/UAPSD special cases. Important symbols: `ath_tx_prepare()`, `ath_tx_start()`, `ath_tx_fill_desc()`, `ath_tx_sched_aggr()`, `ath_tx_form_aggr()`, `ath_tx_complete_aggr()`, `ath_tx_processq()/ath_tx_edma_tasklet()`, plus helpers for rate selection, per-rate power, BAW management, airtime accounting, and queue setup/update. Dependencies/integration: deeply tied to mac80211 TXQ APIs, DMA mapping, ath9k HW descriptor ops, rate control feedback, power-save/UAPSD, BT coexistence, PAPRD, and both legacy and EDMA hardware models. Risks/study notes: this is the concurrency hotspot of the driver; correctness depends on subtle lock boundaries, `retry_q` ordering, stale holding descriptors, sequence-number/BAR handling, and revision-specific TX power logic.
