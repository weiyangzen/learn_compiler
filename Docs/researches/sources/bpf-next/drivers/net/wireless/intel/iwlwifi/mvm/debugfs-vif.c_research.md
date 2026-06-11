# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs-vif.c

Source group: `group-002814-a17570126fff`
Grouped report: `Docs/researches/groups/group-002814-a17570126fff_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs-vif.c`
- Purpose: per-VIF debugfs controls and reports for power management, beacon filter, low-latency, quota, PHY info, and misc VIF/link diagnostics.
- Important symbols: `iwl_dbgfs_pm_params_*`, `iwl_dbgfs_bf_params_*`, `iwl_dbgfs_low_latency_*`, `iwl_dbgfs_rx_phyinfo_*`, `iwl_dbgfs_quota_min_*`; registration happens in `iwl_mvm_vif_add_debugfs()` and symlink/link helpers.
- Dependencies: `debugfs.h` wrapper macros, `wiphy_locked_debugfs_write()`, MVM power/beacon-filter/quota/low-latency helpers, and VIF/link debug state stored in `struct iwl_mvm_vif`.
- Integration role: exposes runtime tuning and observability hooks per interface, with some writes immediately reprogramming firmware/mac state.
- Risks: user input validation is manual and uneven; many writes take `mvm->mutex` and change live behavior; link-level debugfs support is mostly scaffolding here (`iwl_mvm_debugfs_add_link_files()` is empty).
- Study notes: useful to map which runtime knobs are intended for testing versus persisted driver policy; cross-check file names with the wrapper macros in `debugfs.h`.
