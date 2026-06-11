# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/3945-debug.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/3945-debug.c`
Purpose: debugfs readout helpers for Intel 3945 firmware statistics in the separate `iwlegacy` stack.
Important symbols/configuration: `il3945_stats_flag`; debugfs read handlers for RX, TX, and general uCode stats; exported ops table `il3945_debugfs_ops`.
Dependencies: `common.h`, `3945.h`, `struct il_priv`, firmware stats structs (`iwl39_stats_*`), debugfs/simple-read helpers.
Integration role: formats current/accumulated/delta/max firmware counters into human-readable debug output for the 3945 driver; this is observational tooling, not datapath logic.
Risks/study notes: only safe when `il_is_alive(il)`; buffer sizing is heuristic and formatting-heavy; nearly every field is endian-converted at read time, so these functions document firmware stats layout expectations for 3945-specific telemetry.
