## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.c`

**Purpose:** This chunk is the debug/reporting and version-selection tail of Realtek `rtw89` Wi-Fi/Bluetooth coexistence logic. It formats coexistence state into a caller-provided buffer, selects parser/report variants based on firmware coexistence feature versions, reads selected hardware grant/register status, and exposes a couple of notification helpers.

**Important symbols/configuration:**
- `rtw89_btc_dump_info()` is the main dump aggregator. It prints BTC feature sub-version compatibility, then appends CX, WL, BT, DM, firmware DM, monitor-register, GPIO-debug, and summary sections.
- `_show_wl_info()`, `_show_bt_info()`, `_show_dm_info()` print high-level Wi-Fi, Bluetooth, and coexistence decision-manager state gated by `btc->dm.coex_info_map`.
- `_show_fbtc_*()` functions decode firmware BTC reports: TDMA policy, slots, cycle statistics variants `v2/v3/v4/v5/v7`, null-status, firmware step traces, GPIO debug, monitor registers, and summary report variants.
- Version switches are driven by `btc->ver` feature fields such as `fcxcysta`, `fcxstep`, `fcxmreg`, `fcxbtcrpt`, `fwlrole`, `fcxinit`, `fcxbtscan`, `fcxbtafh`, and `fcxgpiodbg`.
- String mapping helpers (`steps_to_str()`, `id_to_slot()`, `id_to_evt()`, `id_to_polut()`, `id_to_regtype()`, `id_to_gdbg()`, `id_to_mode()`, `id_to_ant()`) convert internal enum values to readable dump text.
- `_get_gnt()` reads chip-specific grant-control/status registers for RTL8852A/B/C, RTL8851B, and RTL8852BT paths.
- `rtw89_coex_recognize_ver()` selects `btc->ver` by matching `chip_id` and firmware suit version against `rtw89_btc_ver_defs`.
- Exported helpers: `rtw89_btc_ntfy_preserve_bt_time()` sleeps to preserve BT A2DP time unless SER handling is active; `rtw89_btc_ntfy_conn_rfk()` records connection RFK state.

**Dependencies/integration role:**
- Heavily depends on `struct rtw89_dev`, `struct rtw89_btc`, nested BTC firmware report unions, chip metadata, register constants, and Linux helpers/macros such as `scnprintf`, `FIELD_GET`, `GENMASK`, `BIT`, `ARRAY_SIZE`, `le16_to_cpu`, and `le32_to_cpu`.
- Firmware report validity is checked through `rtw89_btc_rpt_cmn_info.valid` and requested firmware version matching in step decoders.
- Debug output can actively request or stop firmware reports using `rtw89_btc_fw_en_rpt()` for BT version, scan info, TX power level, AFH maps, LE AFH maps, and BT device info.
- Hardware status integration uses `rtw89_mac_read_lte()`, `rtw89_read32()`, and `rtw89_mac_get_ctrl_path()`.
- The dump path is likely consumed by debugfs or driver diagnostics, but this chunk only shows the formatter and exported symbols, not the caller registration.

**Risks and sharp edges:**
- The dump functions trust many firmware-provided counters and version-selected struct layouts; wrong `btc->ver` selection or firmware/driver sub-version mismatch can produce misleading output.
- Numerous `scnprintf(p, end - p, ...)` calls assume `p` does not advance past `end`; `scnprintf` bounds writes, but return accumulation can still make later `end - p` underflow if earlier returns exceed remaining size.
- Several loops index arrays using firmware-provided `reg_num` or calculated ring positions; visible code does not show clamping against `chip->mon_reg` or `mreg_val` array sizes.
- `_show_fbtc_step_v3()` formats `diff_t` with a string selected from slot/event ID but does not visibly print the diff value correctly: `"-> %s(%02d)"` passes `diff_t` as the numeric argument after the string.
- `_show_mreg_v1()` / `_show_mreg_v2()` contain `if (i >= pmreg->reg_num)` inside a loop where `i < pmreg->reg_num`, so that newline branch is unreachable.
- Some output uses mixed `\n`, `\n\r`, and `\r` formatting, which can make diagnostics uneven depending on display path.
- `_show_summary_v1()` assigns `dm->error.map.wl_rfk_timeout = bt->rfk_info.map.timeout`; the label suggests WL RFK timeout but value comes from BT timeout state, which deserves scrutiny in surrounding code.

**Study notes:**
- Read this chunk as a compatibility matrix: most complexity comes from decoding multiple firmware report ABI versions, not from coexistence decisions themselves.
- The key diagnostic flow is `rtw89_btc_dump_info()` → version-gated `_show_*()` helpers → `scnprintf` sections.
- For firmware ABI work, focus on `btc->ver` fields and their corresponding `union` members; each `fcx*` selector maps to a specific report layout.
- For hardware debugging, inspect `_get_gnt()` and `_show_mreg_v*()` because they bridge firmware coexistence state with live MAC/LTE grant registers and monitored register snapshots.
