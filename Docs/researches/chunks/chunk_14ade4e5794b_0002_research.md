# Chunk Research: chunk_14ade4e5794b_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/coex.c`
Line range: 8850-11906

## Scope and Role

This chunk is the diagnostic and version-dispatch tail of Realtek RTW89 Bluetooth/Wi-Fi coexistence support. It formats coexistence state into a caller-provided dump buffer, decodes multiple firmware report versions, selects the driver-side BTC feature contract for the loaded firmware, and exposes two small notification helpers.

Line 8850 starts inside the end of `_show_cx_info()` from the previous chunk. The visible tail enables or disables the BT version-info firmware report, formats WL/BT firmware versions, selects module metadata layout by `ver->fcxinit`, and prints hardware/RFE/antenna coexistence information before returning.

The complete visible section then defines WL status display, BT profile/status display, enum-to-string mapping helpers, DM and firmware-report display helpers, monitored-register display helpers, summary display helpers for several BTC report-control versions, the exported `rtw89_btc_dump_info()` aggregator, `rtw89_coex_recognize_ver()`, `rtw89_btc_ntfy_preserve_bt_time()`, and `rtw89_btc_ntfy_conn_rfk()`.

## Visible APIs and Helpers

- `_show_wl_role_info()` iterates `btc->ver->max_role_num` and `RTW89_MAC_NUM`, chooses `cx.wl.rlink_info[i][j]` for `fwlrole == 8` or legacy `cx.wl.link_info[i]`, and prints active role, link, RSSI, traffic, retry, and drop details.
- `_show_wl_info()` is gated by `BTC_COEX_INFO_WL`, selects the active `link_mode` field from one of the `role_info`, `role_info_v1`, `role_info_v2`, `role_info_v7`, or `role_info_v8` layouts according to `ver->fwlrole`, prints WL status flags, and delegates per-role formatting to `_show_wl_role_info()`.
- `enum btc_bt_a2dp_type` defines local names for legacy and TWS A2DP report type values used in the BT profile formatter.
- `_show_bt_profile_info()` prints optional HFP, HID, A2DP, and PAN profile details from `btc->cx.bt.link_info`, including type-specific values, SUT power levels, and golden-RX shifts.
- `_show_bt_info()` is gated by `BTC_COEX_INFO_BT`; it prints BT enable/connect/profile/link/counter/raw-info state, conditionally requests firmware-side scan-info, TX-power, AFH-map, BLE AFH-map, and device-info reports via `rtw89_btc_fw_en_rpt()`, and decodes scan-info and TX-power data when available.
- Macro families `CASE_BTC_*` feed string conversion helpers for policy, slot, event, init mode, antenna path, POLUT, monitor-register type, and GPIO debug identifiers.
- `steps_to_str()`, `id_to_slot()`, `id_to_evt()`, `id_to_mode()`, `id_to_ant()`, `id_to_polut()`, `id_to_regtype()`, and `id_to_gdbg()` are local diagnostic conversion APIs. Unknown values return strings such as `"unknown"` or `"unknown step"`.
- `scnprintf_segment()` formats ring-buffered DM steps in fixed-width groups, and `_show_dm_step()` chooses the correct start index from `dm->dm_step.step_ov` and `step_pos`.
- `_show_dm_info()` is gated by `BTC_COEX_INFO_DM`; it prints current coexistence action, reason, antenna path, init mode, DM flags, offload mismatch, RF TRX parameters, WL TX limits, BT slot length, and BT scan-priority control.
- `_show_error()`, `_show_fbtc_tdma()`, `_show_fbtc_slots()`, `_show_fbtc_cysta_v2()`, `_show_fbtc_cysta_v3()`, `_show_fbtc_cysta_v4()`, `_show_fbtc_cysta_v5()`, `_show_fbtc_cysta_v7()`, `_show_fbtc_nullsta()`, `_show_fbtc_step_v2()`, and `_show_fbtc_step_v3()` decode individual firmware report sections into the dump buffer.
- `_show_fw_dm_msg()` is the firmware-DM-message dispatcher. It is gated by `BTC_COEX_INFO_DM`, then chooses cycle-stat and step decoders by `ver->fcxcysta` and `ver->fcxstep`.
- `_get_gnt()` reads chip-specific grant-control/status registers for RTL8852A/B, RTL8851B, RTL8852BT, and RTL8852C, filling `struct rtw89_mac_ax_coex_gnt`.
- `_show_gpio_dbg()` prints firmware GPIO debug routing when `rpt_fbtc_gpio_dbg.cinfo.valid` and the report enable map are set; it selects v7 or v1 report layout by `ver->fcxgpiodbg`.
- `_show_mreg_v1()`, `_show_mreg_v2()`, and `_show_mreg_v7()` are monitor-register/HW-status display helpers selected later by `ver->fcxmreg`.
- `_show_summary_v1()`, `_show_summary_v4()`, `_show_summary_v5()`, `_show_summary_v105()`, `_show_summary_v7()`, and `_show_summary_v8()` summarize H2C/C2H/report/mailbox/RFK/AOAC/notification counters for different firmware report-control layouts.
- `rtw89_btc_dump_info()` is the main exported dump API for this section. It increments `BTC_NCNT_SHOW_COEX_INFO`, prints FW/driver BTC feature subversion pairs, calls the visible and prior-chunk `_show_*` sections, dispatches versioned monitor-register and summary decoders, and returns the number of bytes written.
- `rtw89_coex_recognize_ver()` selects `btc->ver` from `rtw89_btc_ver_defs` by matching `chip->chip_id` and the loaded normal firmware suit version code, falling back to `RTW89_DEFAULT_BTC_VER_IDX`.
- `rtw89_btc_ntfy_preserve_bt_time()` is exported. It avoids sleeping during SER handling, returns unless A2DP exists, and otherwise sleeps for `ms * 1000` microseconds with `fsleep()`.
- `rtw89_btc_ntfy_conn_rfk()` is exported and directly updates `rtwdev->btc.cx.wl.rfk_info.con_rfk`.

## Control Flow

The diagnostic flow is buffer-append oriented. Each `_show_*` helper uses `char *p` and `end = buf + bufsz`, appends through `scnprintf(p, end - p, ...)`, and returns `p - buf` so callers can advance their own write pointer.

Most display helpers are feature-gated. WL, BT, DM, MREG, and summary sections return zero when their bit is absent from `btc->dm.coex_info_map`. Firmware-backed report decoders also return zero if the matching `rpt_* .cinfo.valid` bit is false or if feature versions do not match.

Version dispatch is pervasive. WL role display chooses between legacy per-role links and v8 per-role/per-MLD-link records. WL mode display chooses one of five role-info layouts. BT scan display chooses `scan_info_v1` for `fcxbtscan == 1` and `scan_info_v2` for `fcxbtscan == 2`. Cycle statistics choose v2/v3/v4/v5/v7 by `ver->fcxcysta`; step reporting chooses v2/v3 by `ver->fcxstep`; MREG reporting chooses v1/v2/v7 by `ver->fcxmreg`; summary reporting chooses v1/v4/v5/v105/v7/v8 by `ver->fcxbtcrpt`.

Some display paths have side effects beyond formatting. `_show_bt_info()` enables or disables several firmware report streams depending on missing or relevant data. `_show_summary_v1()` and `_show_summary_v4()` update `bt->rfk_info.map.timeout` from BT RFK timeout counters and mirror that into `dm->error.map.wl_rfk_timeout`. `_show_mreg_v1()` and `_show_mreg_v2()` call `_get_gnt()` and `rtw89_mac_get_ctrl_path()`, while `_show_mreg_v7()` reads the control path but uses cached `dm->gnt` values.

Cycle-stat decoders reconstruct ring-buffered cycle history. The v2-v5 helpers compute a half-sized slot-pair ring from `BTC_CYCLE_SLOT_MAX / 2`, derive `c_begin` and `c_end` from the reported cycle count, and print recent BT/WL slot durations. v7 uses similar ring logic but adds WL RX error ratio and optional A2DP transaction details.

Step decoders reconstruct firmware trace rings differently by version. `_show_fbtc_step_v2()` walks from `pos_old` to `pos_new`, handles wraparound in a small state machine, and uses either a fixed `trace_step` for fcxctrl 1/7 or `btc->ctrl.ctrl.trace_step`. `_show_fbtc_step_v3()` first checks whether the firmware step report is enabled in `pfwinfo->rpt_en_map`, then reconstructs the newest `FCXDEF_STEP` entries from a monotonically increasing counter.

`rtw89_btc_dump_info()` is the visible top-level orchestration point. It emits feature compatibility status first, then calls CX, WL, BT, DM, FW-DM, monitor-register, GPIO-debug, and summary sections in a fixed order. Its output depends strongly on the current `btc->ver` selected by `rtw89_coex_recognize_ver()` and on the current firmware report validity flags populated earlier in the file.

## State and Data Model

The central state object is `rtwdev->btc`. This chunk reads and occasionally mutates `btc->cx`, `btc->dm`, `btc->fwinfo`, `btc->ctrl`, `btc->mdinfo`, `btc->ver`, `btc->policy_type`, `btc->lps`, `btc->bt_req_len`, `btc->manual_ctrl`, `btc->ant_type`, and `btc->hubmsg_cnt`.

WL state comes from `btc->cx.wl`: status bitfields, scan info, AFH channel map, role-info versioned layouts, active link records, scoreboard value, RFK info, firmware version info, PTA request MAC, and BT POLUT type per MAC.

BT state comes from `btc->cx.bt`: enable state, BTG type, ignore-WL flag, mailbox availability, RFK state, raw BT info bytes, scan-info reports, BT firmware version info, run-patch-code state, and `link_info` profile descriptors, counters, AFH maps, power-level descriptions, RSSI, role, and activity flags.

DM state drives both behavior and display: `coex_info_map` gates sections, `run_reason` and `run_action` name the last coexistence decision, `dm_step` stores the driver-side action history, `tdma_now` and `slot_now` describe active coexistence schedules, `rf_trx_para` stores RF adjustment levels, `wl_tx_limit` stores TX-limit policy, `cnt_dm` and `cnt_notify` are local counters, and `error` stores driver-visible error state.

Firmware report data is stored under `btc->fwinfo` in versioned unions: `rpt_ctrl`, `rpt_fbtc_tdma`, `rpt_fbtc_cysta`, `rpt_fbtc_nullsta`, `rpt_fbtc_step`, `rpt_fbtc_gpio_dbg`, and `rpt_fbtc_mregval`. The chunk relies heavily on `le16_to_cpu()` and `le32_to_cpu()` because these report structures carry little-endian firmware data.

Hardware access state is mixed with cached state. `_get_gnt()` reads LTE/MAC grant registers directly for older chip families and RTL8852C, while `_show_mreg_v7()` uses `dm->gnt`. Monitor-register value reports are indexed against `rtwdev->chip->mon_reg[i]`, and version selection depends on `rtwdev->chip->chip_id` plus firmware suit version.

## Dependencies

- Kernel formatting and utility APIs: `scnprintf()`, `FIELD_GET()`, `GENMASK()`, `BIT()`, `ARRAY_SIZE()`, `le16_to_cpu()`, `le32_to_cpu()`, `test_bit()`, and `fsleep()`.
- RTW89 core types and constants: `struct rtw89_dev`, `struct rtw89_btc`, versioned BTC report structures, `RTW89_PHY_0`, `RTW89_PHY_1`, `RTW89_MAC_NUM`, `MLME_NO_LINK`, `RTW89_TFC_UL`, `RTW89_FLAG_SER_HANDLING`, and chip IDs such as `RTL8852A`, `RTL8852B`, `RTL8851B`, `RTL8852BT`, and `RTL8852C`.
- BTC report and counter constants: `BTC_COEX_INFO_*`, `RPT_EN_*`, `BTF_EVNT_*`, `BTFRE_EXCEPTION`, `BTC_BCNT_*`, `BTC_WCNT_*`, `BTC_NCNT_*`, `BTC_DCNT_*`, `BTC_CYCLE_SLOT_MAX`, `FCXDEF_STEP`, `CXST_MAX`, `CXSTEP_*`, `CXBCN_*`, `CXT_*`, `CXSCAN_*`, and scan profile indices.
- Prior helpers in this file: `_show_cx_info()` begins before the chunk and is completed at lines 8850-8892; `id_to_mlme_state()` and `id_to_linkmode()` are defined earlier; `rtw89_btc_fw_en_rpt()` and `rtw89_btc_fw_rpt_ver()` are also earlier dependencies.
- Firmware and MAC helpers outside this chunk: `rtw89_fw_suit_get()`, `RTW89_FW_SUIT_VER_CODE()`, `rtw89_debug()`, `rtw89_mac_read_lte()`, `rtw89_read32()`, and `rtw89_mac_get_ctrl_path()`.
- Hardware register symbols and bit masks: `R_AX_LTE_SW_CFG_1`, `R_AX_GNT_VAL`, `R_AX_GNT_SW_CTRL`, `R_AX_GNT_VAL_V1`, and associated `B_AX_GNT_*` fields.
- Global version table data: `rtw89_btc_ver_defs` and `RTW89_DEFAULT_BTC_VER_IDX`, which define the feature-version values used by every dispatcher in this chunk.

## Risks and Invariants

- Buffer accounting assumes `end - p` remains a sane positive `size_t`. As with many kernel dump helpers, if cumulative `scnprintf()` results are allowed to advance `p` beyond `end`, later `end - p` can underflow. Correctness depends on callers passing a large enough dump buffer and `scnprintf()` returning bounded counts as expected.
- Display code has side effects. Calling `rtw89_btc_dump_info()` is not purely observational because `_show_bt_info()` toggles firmware report subscriptions and summary v1/v4 can update RFK timeout/error state.
- Version fields must match firmware report layouts. A wrong `btc->ver` selection can read the wrong union member, use the wrong endian/field width, or misinterpret counters. `rtw89_coex_recognize_ver()` therefore becomes a critical prerequisite for this diagnostic tail.
- Several loops trust firmware-provided counts. `_show_mreg_v1()`, `_show_mreg_v2()`, and `_show_mreg_v7()` iterate to `pmreg->reg_num` and index `chip->mon_reg[i]` plus `mreg_val[i]`; safety depends on report parsing or firmware contracts keeping `reg_num` within the allocated arrays.
- `_show_wl_role_info()` loops over `RTW89_MAC_NUM` even when `fwlrole != 8`, repeatedly selecting the same `link_info[i]`. This may intentionally reuse a common loop shape, but it risks duplicated legacy role output unless other state or constants make the inner loop harmless.
- `plink->client_cnt - 1` is printed without an explicit zero guard. If firmware/driver state ever exposes an active role with zero clients, the unsigned decrement can display a wrapped value.
- `_show_fbtc_step_v3()` appears to format `diff_t` with a `%02d` placeholder but passes only the slot/event string argument after the ternary expression. If this source is compiled as-is, this is a varargs format mismatch risk in a diagnostic path.
- Some v7 cycle-stat fields use names such as `leak_slot.tamx`; this may be an intentional struct field name, but it is close enough to `tmax` that cross-checking the struct definition is warranted.
- Summary v7/v8 validity checks treat `wl->status.map.lps != BTC_LPS_RF_OFF` differently from v1/v4/v5/v105 checks that require `!wl->status.map.lps`. This may be intentional for newer LPS states, but it is a version-specific invariant.
- `rtw89_btc_ntfy_preserve_bt_time()` multiplies caller-provided `ms` by 1000 in a `u32` expression before passing to `fsleep()`. Very large `ms` values could wrap; intended callers likely pass small coexistence-preservation delays.
- The report contains mixed newline styles (`\n` and `\n\r`). This is visible throughout diagnostics and may matter to tools that parse the dump text.

## Unresolved Cross-Chunk References

- The start of `_show_cx_info()` is before line 8850; earlier lines are needed to document all CX-status fields, local variables, and the initial gating for the partial function tail visible here.
- `id_to_mlme_state()`, `id_to_linkmode()`, `_send_fw_cmd()`, `rtw89_btc_fw_en_rpt()`, `rtw89_btc_fw_rpt_ver()`, report parsing, and all state-population paths are earlier in `coex.c`.
- The definitions of `struct rtw89_btc_ver`, all versioned report structures, counters, report IDs, and policy/action constants are outside this chunk in RTW89 coexistence headers and earlier source sections.
- The producer side for `btc->fwinfo.rpt_*` data is outside this range. Understanding when `cinfo.valid`, `req_fver`, `len_mismch`, `fver_mismch`, and `err[]` are set requires the C2H/report parsing code before this chunk.
- The callers of `rtw89_btc_dump_info()`, `rtw89_coex_recognize_ver()`, and the two exported notifier helpers are outside this chunk. Those callers define locking context, buffer size, sleepability, and whether diagnostic side effects are acceptable.
- Chip-specific monitor-register table lengths and grant-source semantics are not visible here; they are required to prove that MREG loops and grant display paths are bounded for every supported chip.
