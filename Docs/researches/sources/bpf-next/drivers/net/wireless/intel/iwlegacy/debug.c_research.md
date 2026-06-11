# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/debug.c

Source group: `group-002800-d4a7ac558300`
Grouped report: `Docs/researches/groups/group-002800-d4a7ac558300_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/debug.c`
- Purpose: implements `iwlegacy` debugfs exposure and packet/interrupt statistics helpers.
- Important symbols/configuration: `il_update_stats()` classifies TX/RX frames into management/control/data counters; many `il_dbgfs_*_read/write` handlers expose NVM, SRAM, stations, channels, status bits, interrupt stats, queues, calibration state, RXON flags, watchdog timeout, forced reset, etc.; registration is centralized in `il_dbgfs_register()`.
- Dependencies/integration: depends on `struct il_priv` state from `common.h`, debugfs/kernel file APIs, mac80211 frame helpers, EEPROM helpers, target-memory accessors, and per-hardware debugfs callbacks via `il->debugfs_ops`.
- Risks/study notes: most handlers read shared driver state without explicit locking, acceptable for debugfs but potentially inconsistent. Some buffer sizing is heuristic, and write handlers parse simple user text inputs with minimal validation. `wd_timeout` mutates `il->cfg->wd_timeout`, so config is not purely static at runtime.
