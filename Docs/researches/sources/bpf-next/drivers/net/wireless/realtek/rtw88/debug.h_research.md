# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/debug.h

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/debug.h`
- Purpose: public debug/debugfs interface and debug-mask definitions.
- Important symbols: `enum rtw_debug_mask` defines log categories (`RTW_DBG_FW`, `RTW_DBG_COEX`, `RTW_DBG_HW_SCAN`, `RTW_DBG_DEBUGFS`, etc.) plus `RTW_DBG_ALL`.
- Configuration gates: `CONFIG_RTW88_DEBUGFS` exposes real declarations for `rtw_debugfs_init()`, `rtw_debugfs_deinit()`, and `rtw_debugfs_get_simple_phy_info()`; otherwise they compile to no-ops. `CONFIG_RTW88_DEBUG` similarly switches `rtw_dbg()` and `rtw_dbg_is_enabled()`.
- Dependencies: expects global `rtw_debug_mask` and `struct rtw_dev`/`struct seq_file` from other headers; logging macros wrap kernel `dev_info/dev_warn/dev_err`.
- Integration role: this header is the compile-time boundary that lets other driver files call debug helpers without sprinkling local `#ifdef`s.
- Risks/study notes: `rtw_dbg_is_enabled()` ignores `rtwdev` and only checks the global mask; the `rtw_info`/`rtw_warn`/`rtw_err` macros are always active, unlike `rtw_dbg()`.
