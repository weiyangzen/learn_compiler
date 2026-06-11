# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/debug.c

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/debug.c`
- Purpose: implements `rtw88` debugfs nodes under `CONFIG_RTW88_DEBUGFS` and runtime debug printing under `CONFIG_RTW88_DEBUG`.
- Core data model: `struct rtw_debugfs_priv` stores `rtwdev`, per-node read/write callbacks, and a union for node-specific state (`cb_data`, RF args, register read args, reserved-page args, DM-cap bit). `struct rtw_debugfs` is a fixed manifest of all exposed debugfs entries.
- Important entrypoints: `rtw_debugfs_init()` clones `rtw_debugfs_templ`, creates `rtw88/` under `wiphy->debugfsdir`, and registers nodes via `rtw_debugfs_add_*`; `rtw_debugfs_deinit()` just frees the duplicated template; `rtw_dbg()` prints masked debug logs when `CONFIG_RTW88_DEBUG` is enabled.
- Exposed functionality: MAC/BB page dumps, arbitrary MAC/BB register read/write, RF read/write/dump, firmware H2C injection, fixed-rate override, CAM dump, reserved-page FIFO dump, PHY/coex/adaptivity state, firmware crash trigger, lowest-rate forcing, and DM capability toggles.
- Dependencies: heavy use of HCI register helpers (`rtw_read*`, `rtw_write*`, `rtw_read_rf`, `rtw_write_rf`), firmware FIFO dumping (`rtw_fw_dump_fifo()`), coexistence helpers, PHY adaptivity, security CAM registers, and `rtwdev->dm_info` / `hal` / `stats`.
- Concurrency/integration: several paths correctly lock `rtwdev->mutex` around RF, CAM, coexistence, reserved-page, and firmware-touching operations, but some plain register accesses and state writes are unlocked because debugfs is meant for diagnostics/manual override.
- Risks: debugfs writes accept raw addresses/values and can directly mutate MAC/BB/RF state; `fw_crash` intentionally triggers recovery; `dm_cap` uses inverted semantics (`dm_flags & BIT(bit)` means disabled, shown with `-`); input validation is minimal beyond simple parsing and length checks.
- Study notes: the macro-built template (`rtw_debug_priv_*`) is the key to understanding node registration; `file_ops_single_rw` nodes use seq_file state for readback after prior write, while pure write nodes use `file_ops_common_write`.
