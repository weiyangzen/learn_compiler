# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/debug.h

Source group: `group-002892-78c708595cff`
Grouped report: `Docs/researches/groups/group-002892-78c708595cff_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/debug.h`
- Purpose: declares the public debugging interface for the rtw89 driver and provides compile-time stubs when debug features are disabled.
- Important symbols/configuration:
  - `enum rtw89_debug_mask` defines bit positions for all runtime log categories, from TX/RX and RFK through SER, FW, BTC, MLO-related state, and `RTW89_DBG_UNEXP`.
  - `enum rtw89_debug_mac_reg_sel` provides the page selectors used by `debug.c` MAC register dumping.
  - `rtw89_info/warn/err` are thin `dev_*` wrappers; `rtw89_debug()` and `rtw89_hex_dump()` are conditional on `CONFIG_RTW89_DEBUGMSG`.
  - `rtw89_debugfs_init()` / `deinit()` are either real declarations or inline no-ops depending on `CONFIG_RTW89_DEBUGFS`.
- Dependencies/integration:
  - Includes `core.h` for `struct rtw89_dev` and shared types.
  - This header is the compile-time contract used by non-debug code: callers can always invoke `rtw89_debug()` or `rtw89_debugfs_init()`, and the header chooses real behavior vs empty inline fallback.
- Risks:
  - The debug mask is a global `unsigned int`; category growth is limited to 32 bits unless widened elsewhere.
  - `rtw89_hex_dump()` and `rtw89_debug_is_enabled()` ignore `rtwdev` and only consult the global mask, so per-device logging isolation is not available in this interface.
- Study notes:
  - This header is small but central: the mask enum is the taxonomy for most driver-internal logging sites, and the config-guarded stubs explain why debug callsites do not need `#ifdef`s.
