# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.c/chunk-1534a30b17ba-00001-of-00002_research.md` |
| 2 | 262144-362000 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.c/chunk-1534a30b17ba-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-1534a30b17ba-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.c`

This chunk implements most of the Realtek `rtw89` Bluetooth/Wi-Fi coexistence state machine: firmware report parsing, H2C/C2H coexistence command plumbing, TDMA/slot policy generation, antenna grant control, scoreboard handling, WLAN/BT role tracking, and notification entry points from scan, power, RFK, station traffic, role changes, and packet events.

Important symbols and configuration:
- `RTW89_COEX_VERSION`, `FCXDEF_STEP`, `BTC_E2G_LIMIT_DEF` define driver-side coexistence versioning and default timing knobs.
- `t_def[]`, `s_def[]`, and `cxtbl[]` are the core TDMA template, slot template, and coexistence table presets used to construct firmware policies.
- `rtw89_btc_ver_defs[]` maps chip IDs and firmware versions to firmware ABI/report versions: `fcxbtcrpt`, `fcxtdma`, `fcxslots`, `fcxcysta`, `fwlrole`, `frptmap`, `drvinfo_type`, `info_buf`, MLO/OSI support, and desired BT coexistence version.
- `enum btc_cx_poicy_type` encodes policy IDs as `(main_type << 8) | subtype`; these are later decoded by `rtw89_btc_set_policy*()`.
- `btc_scanning_map` groups WLAN transient states treated as scan/linking-sensitive coexistence states.
- Packed TLV/report structs define firmware ABI payload layouts, including v1/v7/v8 variants.

Key control flow:
- `_send_fw_cmd()` validates H2C payload length, WLAN init state, and low-power/RF-off state before calling `rtw89_fw_h2c_raw_with_hdr()`.
- `_reset_btc_var()` clears selected BTC state areas and initializes default TDMA/slot tables based on firmware slot ABI version.
- `_chk_btc_report()` and `_parse_btc_report()` parse firmware C2H report buffers, validate expected report lengths per firmware ABI version, update cached report data, and raise error counters/flags for hangs, mismatches, slot drift, version mismatch, and buffer mismatch.
- `_append_tdma()`, `_append_slot_v1()`, `_append_slot_v7()`, and `_fw_set_policy()` serialize changed TDMA/slot state into policy TLVs and send `SET_CX_POLICY`.
- `rtw89_btc_set_policy()` and `rtw89_btc_set_policy_v1()` translate policy IDs into concrete TDMA/slot durations, slot types, and coexistence tables.
- `_run_coex()` is the central decision engine. It updates state, rejects manual/uninitialized/RF-off cases, checks freerun, then selects actions based on WLAN mode, BT state/profile, scan/linking/RFK state, and control flags. It ends with `_action_common()` to apply shared side effects.
- Notification APIs such as `rtw89_btc_ntfy_init()`, `rtw89_btc_ntfy_scan_start/finish()`, `rtw89_btc_ntfy_role_info()`, `rtw89_btc_ntfy_radio_state()`, `rtw89_btc_ntfy_wl_rfk()`, and `rtw89_btc_ntfy_wl_sta()` update BTC state and invoke `_run_coex()`.

Dependencies and integration:
- Depends heavily on local rtw89 headers: `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, `reg.h`.
- Calls chip ops through `rtwdev->chip->ops`, including BTC RF config, grant config, TX power/RX gain control, BTG/pre-AGC control, BT RSSI conversion, and standby behavior.
- Integrates with mac80211/wiphy locking and station iteration through `lockdep_assert_wiphy()`, `wiphy_delayed_work_*()`, `ieee80211_iterate_stations_atomic()`, and RCU helpers.
- Firmware ABI integration is version-gated throughout; the same logical report or driver-info command may use different structs and C2H function IDs depending on `btc->ver`.
- Exported symbols visible in this chunk include `rtw89_btc_set_policy`, `rtw89_btc_set_policy_v1`, and `rtw89_btc_ntfy_wl_rfk`.

Risks and notable issues visible in the chunk:
- `_parse_btc_report()` checks `index + 2 >= ver->info_buf` before reading `btc_prpt->len`, but the actual received buffer size is `buf_len`; malformed short C2H buffers may risk reading beyond the received data if `buf_len` is smaller than `ver->info_buf`.
- `_set_bt_afh_info_v1()` computes `en`, `ch`, and `bw`, but stores zeroed `buf[]` values into `wl_afh`; it also logs/increments only when `_send_fw_cmd()` returns nonzero. Both look suspicious from the visible code.
- `_set_wl_preagc_ctrl()` uses `rinfo_v7->dbcc_2g_phy` in the `role_ver == 8` branch, likely an accidental cross-version field reference.
- In `_chk_btc_report()` for `fcxcysta == 2`, the second hang check uses `BTC_DCNT_W1_HANG` with `CXST_B1`; other versions use `BTC_DCNT_B1_HANG`, so this may be a copy/paste error.
- Many ABI paths depend on exact struct sizes and little-endian conversions. Any mismatch between `rtw89_btc_ver_defs[]` and firmware payloads causes reports to be rejected or state to desynchronize.
- Policy serialization relies on `btc->policy_len` bounds. v7 slot appending checks capacity, but v1 slot appending does not visibly check `RTW89_BTC_POLICY_MAXLEN` per slot before writing.

Study notes:
- Start with `_run_coex()` to understand the decision tree, then follow `_action_by_bt()` and the `_action_wl_*()` helpers for policy selection.
- Read `rtw89_btc_set_policy_v1()` alongside `t_def[]`, `s_def[]`, and `cxtbl[]`; this is where abstract coexistence policy IDs become concrete TDMA and slot tables.
- Treat `rtw89_btc_ver_defs[]` as the firmware ABI compatibility matrix. Most branching in this file is driven by those version fields.
- For C2H/H2C behavior, trace `rtw89_btc_c2h_handle()` → `btc_fw_event()` → `_parse_btc_report()` → `_chk_btc_report()`, and `_fw_set_policy()` / `_fw_set_drv_info()` for outbound commands.
- The chunk ends mid-`_show_cx_info()`, so debugfs/display formatting and any later file logic are not visible here.

### Chunk 2: `chunk-1534a30b17ba-00002-of-00002`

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
