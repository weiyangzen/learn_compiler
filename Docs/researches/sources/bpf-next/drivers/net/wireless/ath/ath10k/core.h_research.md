# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/core.h

Source group: `group-002721-8c67a5e6d94e`
Grouped report: `Docs/researches/groups/group-002721-8c67a5e6d94e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/core.h`
- Purpose: primary internal header for ath10k core state, enums, firmware metadata, per-peer/vif/station/debug structures, and exported core APIs.
- Important symbols/config:
  - Utility macros: `MS`, `SM`, `WO`, `host_interest_item_address()`.
  - User/firmware-facing enums: `ath10k_fw_features`, `ath10k_state`, `ath10k_firmware_mode`, `ath10k_cal_mode`, `ath10k_dev_flags`, `ath10k_mem`-adjacent stats/container enums.
  - `struct ath10k_fw_file` and `struct ath10k_fw_components` define the in-memory representation of parsed firmware/board artifacts.
  - `struct ath10k` is the main driver object; it aggregates HIF/HTC/WMI/HTT state, firmware assets, workqueues, locks, peer/vdev maps, scan state, debug/coredump/testmode/thermal/WoW state, and bus parameters.
- Dependencies/integration:
  - Includes ath10k submodules (`htt.h`, `htc.h`, `wmi.h`, `swap.h`, `thermal.h`, `wow.h`, etc.) and mac80211/kernel primitives.
  - Exposes the data model consumed across the whole driver stack; most `.c` files will share `struct ath10k` fields and completion/workqueue conventions defined here.
- Risks:
  - `struct ath10k` is large and highly shared; field ownership is documented inconsistently, so lock discipline (`conf_mutex`, `data_lock`, per-AC locks) matters.
  - Several enums and structs are ABI-like toward firmware or userspace tooling (`ath10k_fw_features`, crash data contents), so changes have compatibility impact.
  - Compile-time feature flags (`CONFIG_ATH10K_DEBUGFS`, `CONFIG_DEV_COREDUMP`, `CONFIG_MAC80211_DEBUGFS`) radically alter available fields/APIs via stubs.
- Study notes:
  - Use comments marking lock protection and state semantics; they are the main guide for safe access patterns.
  - `ath10k_peer_stats_enabled()` is a small but important gate combining driver policy and firmware service advertisement.
  - The header is the best map of which subsystems are first-class in ath10k: scan, recovery, debugfs, spectral, coredump, thermal, WoW, testmode.
