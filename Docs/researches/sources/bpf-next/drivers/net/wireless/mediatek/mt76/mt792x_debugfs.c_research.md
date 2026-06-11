# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_debugfs.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_debugfs.c`
Purpose: shared debugfs helpers exposing TX AMPDU/AMSDU stats, queue depths, and PM timing knobs.

Important symbols/configuration: `mt792x_tx_stats_show()`, `mt792x_queues_acq()`, `mt792x_queues_read()`, PM awake/doze accounting, and idle-timeout get/set helpers.

Dependencies/integration: reads MIB counters through shared MAC helpers and queue state through mt76 structures; intended to be wired by chip-specific debugfs registration.

Risks/study notes: these are read-mostly observability paths, but they do take the device mutex for some reads. Queue accounting mixes hardware queue inspection with software queue structs, which is useful when reconciling backpressure issues.
