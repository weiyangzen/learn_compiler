# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/debugfs.c

Source group: `group-002827-05e49c8a4f3f`
Grouped report: `Docs/researches/groups/group-002827-05e49c8a4f3f_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/debugfs.c`
- Purpose: debugfs control/inspection surface for runtime driver state, firmware stats, low-level register/memory/EEPROM access, host-sleep config, coexistence toggles, histogram data, and forced reset.
- Important symbols/config:
  - Top-level debugfs root `mwifiex_dfs_dir`.
  - Per-file handlers for `info`, `debug`, `getlog`, `histogram`, `regrdwr`, `memrw`, `rdeeprom`, `hscfg`, `debug_mask`, `timeshare_coex`, `reset`, `verext`.
  - Macros generate `file_operations`: `MWIFIEX_DFS_ADD_FILE`, `MWIFIEX_DFS_FILE_*_OPS`.
- Dependencies visible here:
  - Mostly thin wrappers around driver service routines like `mwifiex_get_bss_info()`, `mwifiex_get_stats_info()`, `mwifiex_get_debug_info()`, `mwifiex_send_cmd()`, `mwifiex_set_hs_params()`, `mwifiex_cancel_hs()`, `mwifiex_enable_hs()`.
  - `cfg80211.c` invokes `mwifiex_dev_debugfs_init/remove()` during virtual interface add/remove under `CONFIG_DEBUG_FS`.
- Integration role:
  - Operational introspection and manual control plane for developers/operators.
  - Exposes internal firmware/driver knobs that are not part of cfg80211/ethtool ABI.
- Risks:
  - Powerful low-level mutation paths (`memrw`, `regrdwr`, `reset`) can destabilize hardware/firmware.
  - Several commands use static globals (`saved_reg_*`, `saved_offset`, `saved_bytes`, shared `info`) across all devices/interfaces; this is cross-instance state, not per-file or per-netdev.
  - User input validation is minimal and mostly syntax-level.
- Study notes:
  - `info` and `debug` are the safest first reads for understanding runtime state.
  - `timeshare_coex` is gated on `fw_api_ver == MWIFIEX_FW_V15`, showing version-specific feature exposure.
  - Histogram output documents the driver’s rx-rate index encoding, which complements `cfp.c` rate tables.
