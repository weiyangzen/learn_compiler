# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.h

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.h`
- Purpose: declarations and constants for the shared DM subsystem.
- Important symbols: DIG thresholds, TX power levels (`TXHIGHPWRLEVEL_*`), feature flags (`DYNAMIC_FUNC_*`), RSSI selectors, and exported APIs like `rtl92c_dm_watchdog`, `rtl92c_dm_dynamic_txpower`, and BT coexistence helpers.
- Dependencies/integration: includes `wifi.h`, `rtl8192ce/def.h`, `rtl8192ce/reg.h`, and `fw_common.h`, showing that “common” DM code is still anchored to the 8192C/8192CE register model.
- Risks/study notes: compile-time constants here directly shape runtime behavior in `dm_common.c`; tuning changes are global across all users of this common layer.
