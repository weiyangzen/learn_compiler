# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dbg.c

Source group: `group-002807-25a6eda25fd6`
Grouped report: `Docs/researches/groups/group-002807-25a6eda25fd6_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dbg.c`
- Purpose: main firmware-dump implementation for iwlwifi. It builds both legacy dump files (`iwl_fw_error_dump_file()`) and newer INI/TLV-based dumps (`iwl_dump_ini_file_gen()`), then publishes them through `dev_coredumpsg()`.
- Important symbols/configuration: family-specific PRPH register range tables (`iwl_prph_dump_addr_*`), FIFO dump helpers (`iwl_fwrt_dump_rxf()`, `iwl_fwrt_dump_txf()`), region-iterator framework for INI dumps (`iwl_dump_ini_mem_ops`, `iwl_dump_ini_region_ops[]`), worker entrypoints (`iwl_fw_dbg_collect_desc()`, `iwl_fw_dbg_ini_collect()`, `iwl_fw_error_dump_wk()`), and monitor stop/restart logic (`iwl_fw_dbg_stop_restart_recording()`).
- Dependencies/integration: heavily depends on transport MMIO helpers (`iwl_trans_*`, `iwl_read/write_prph*`, `iwl_trans_read_mem_bytes()`), firmware capability/version gates (`fw_has_capa()`, `iwl_fw_lookup_notif_ver()`), dump format structs from `error-dump.h`, and runtime state in `struct iwl_fw_runtime` such as shared-memory config, paging DB, debug trigger state, and sanitize callbacks.
- Risks: manual size accounting is pervasive (`file_len`, `fifo_len`, `prph_len`, per-region `get_size()`), so mismatches between sizing and fill paths would corrupt dump layout; many iterators mutate device state (fence locking, FIFO read pointers, IMR-to-SRAM copies, reset handshakes) and assume correct ordering; worker-slot management uses bitmaps and delayed work, so stale `dump_data` or uncleared `active_wks` would block later dumps.
- Study notes: follow three paths separately: legacy dump build (`iwl_fw_error_dump_file()`), INI region collection (`iwl_dump_ini_trigger()` + `iwl_dump_ini_mem()`), and recording control (`iwl_fw_dbg_collect_sync()` + stop/restart helpers). Sanitization is intentionally late in some paths, after raw data is copied out.
