# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/debug.c

Source group: `group-002892-78c708595cff`
Grouped report: `Docs/researches/groups/group-002892-78c708595cff_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/debug.c`
- Purpose: implements the rtw89 driver’s debug surface. Two build-time features gate behavior:
  - `CONFIG_RTW89_DEBUGMSG` exports the global `rtw89_debug_mask` module parameter and the formatted `rtw89_debug()` logger.
  - `CONFIG_RTW89_DEBUGFS` builds a large debugfs control/inspection layer around `struct rtw89_debugfs` and per-file `struct rtw89_debugfs_priv`.
- Important symbols/configuration:
  - Generic file plumbing: `rtw89_debugfs_file_read()`, `rtw89_debugfs_file_write()`, lock-aware helpers, and `debugfs_short_fops` tables.
  - Per-node handlers follow a consistent `*_select`, `*_set`, `*_get` pattern; the template `rtw89_debugfs_templ` wires them with options like `RLOCK`, `WLOCK`, and fixed read buffer sizes.
  - TX power dump support is table-driven: `struct txpwr_ent`, `struct txpwr_map`, `dbgfs_txpwr_tables[]`, `__print_txpwr_map()`. The static assertions tie layout tables to register ranges, so register-map drift should fail at build time.
  - Major debugfs features visible here: raw MAC/RF register access, RF/MAC dumps, MAC memory dump, MAC debug-port sweep, H2C injection, early-H2C queueing, firmware crash/SER simulation, BTC info/manual mode, firmware log manual mode, PHY/station/beacon dumps, DM disable bitmap, MLO mode control, and `diag_mac` rule evaluation from firmware-provided diagnostic elements.
- Dependencies/integration:
  - Heavily coupled to core device state (`struct rtw89_dev`, `chip`, `hal`, `fw`, `cam_info`, `stats`) and lower layers in `mac.h`, `phy.h`, `fw.h`, `coex.h`, `sar.h`, `ps.h`, `pci.h`, `reg.h`, `util.h`.
  - Uses mac80211/cfg80211 iteration and locking primitives (`wiphy_locked_debugfs_*`, `ieee80211_iterate_*`, `lockdep_assert_wiphy`), so many reads are expected to run under wiphy lock and after leaving PS/LPS.
  - `diag_mac` consumes firmware element `rtwdev->fw.elm_info.diag_mac`; its parser only handles visible commands (`EQUALV`, `NEQUALV`, `INCREMENT`) and ignores/matches rules by HCI type and active band.
- Risks:
  - Debugfs write paths directly mutate hardware registers/FW state; malformed input usually returns `-EINVAL`, but valid input can still disrupt runtime behavior.
  - Several dumps can be very large (`RSIZE_1M` for debug-port dump) and run long loops over registers; truncation is only mitigated by `rtw89_might_trailing_ellipsis()`.
  - `rtw89_debug_mac_dump_ss_dbg()` is a stub returning `0`, so enabling that flag yields no payload.
  - `rtw89_hex2bin()` returns `ERR_PTR`, but callers collapse all errors to `-EFAULT`; failure detail is lost.
  - `is_dbg_port_valid()` depends on `rtw89_mac_check_mac_en()` return conventions; if that API changes semantics, port filtering can silently invert.
- Study notes:
  - The debugfs layer is intentionally data-driven: understand `rtw89_debugfs_priv` union fields, the template macros, and the `*_add_sec0/sec1` registration helpers first.
  - The biggest maintenance hotspots are the register-selection switch statements (`rtw89_debug_mac_dbg_port_sel()`, CMAC/DMAC dump functions) because they encode chip- and bus-specific debug topology inline.
  - Good entry points for behavior tracing are `rtw89_debugfs_init()`, `rtw89_debug_priv_txpwr_table_get()`, `rtw89_debug_priv_fw_crash_set()`, and `rtw89_mac_diag_iter_all()`.
