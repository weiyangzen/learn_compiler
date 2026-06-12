# Chunk Research: chunk_f2dee4435d9e_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/coex.c`
Line range: 1-8849

## Scope Summary

This chunk covers the main Realtek rtw89 Bluetooth/Wi-Fi coexistence implementation up to the beginning of debug information formatting. It defines coexistence firmware version tables, TDMA/slot policy templates, scoreboard bits, WLAN link-mode classification, BT profile parsing, firmware H2C/C2H report handling, antenna/grant/priority programming, the central coexistence decision state machine, and public notification entry points used by the rest of the driver.

The chunk is not a standalone file view: debug/show helpers continue after line 8849, and some helper macros/functions and most struct definitions live in included headers such as `coex.h`, chip-specific ops, and firmware H2C helpers.

## APIs And Entry Points

- `btc_fw_event()` handles coexistence firmware events, currently dispatching `BTF_EVNT_RPT` into `_parse_btc_report()`.
- `rtw89_btc_set_policy()` and `rtw89_btc_set_policy_v1()` are exported policy builders called through `chip->ops->btc_set_policy()` or directly by chip variants. They translate a `BTC_CXP_*` policy type into TDMA template and slot table state in `btc->dm`.
- `rtw89_coex_act1_work()`, `rtw89_coex_bt_devinfo_work()`, and `rtw89_coex_rfk_chk_work()` are delayed work callbacks that clear transient WLAN states, expire A2DP device-info latency, or handle RFK timeouts before rerunning coexistence.
- `rtw89_btc_ntfy_poweron()`, `rtw89_btc_ntfy_poweroff()`, `rtw89_btc_ntfy_init()`, `rtw89_btc_ntfy_scan_start()`, `rtw89_btc_ntfy_scan_finish()`, `rtw89_btc_ntfy_switch_band()`, `rtw89_btc_ntfy_specific_packet()`, `rtw89_btc_ntfy_role_info()`, `rtw89_btc_ntfy_radio_state()`, `rtw89_btc_ntfy_wl_rfk()`, and `rtw89_btc_ntfy_wl_sta()` are the driver-facing event API for power, scan, role, packet, radio, RFK, and traffic updates.
- `rtw89_btc_ntfy_eapol_packet_work()`, `rtw89_btc_ntfy_arp_packet_work()`, `rtw89_btc_ntfy_dhcp_packet_work()`, and `rtw89_btc_ntfy_icmp_packet_work()` bridge packet detection work items into `rtw89_btc_ntfy_specific_packet()`.
- `rtw89_btc_c2h_handle()` is the C2H entry point for firmware-originated coexistence messages. It remaps function IDs according to negotiated firmware report function version and dispatches report, BT info, scoreboard, register readback, loopback, runinfo, and BT TX-power events.
- `_show_cx_info()` starts at the end of this chunk and formats debug output for coex version/module state; the function continues past this chunk.

## Static Tables, Constants, And Local Types

- `RTW89_COEX_VERSION`, `FCXDEF_STEP`, and `BTC_E2G_LIMIT_DEF` define driver coex version, default firmware trace-step budget, and E2G slot cap.
- `t_def[]` contains TDMA template defaults indexed by `CXTD_*`, covering off, fixed, PS-fixed, auto, PS-auto, and two-slot auto modes.
- `s_def[]` contains default slot descriptors indexed by `CXST_*`, with duration, coexistence table value, and slot type.
- `cxtbl[]` is a fixed table of PTA/coexistence priority encodings used when building slot policies.
- `rtw89_btc_ver_defs[]` maps chip IDs and minimum firmware versions to per-report/per-H2C format versions, buffer sizes, max role counts, OSI/MLO support, and desired BT coex version. The default entry is selected by `RTW89_DEFAULT_BTC_VER_IDX`.
- Local packed structs define firmware TLV wrappers and versioned H2C payload layouts, including report enable control, slot table setup, monitor-register setup, and one-slot updates.
- Enums in this chunk define TDMA modes, MLME state, report-enable map IDs, BT/WL scoreboard bits, PHY maps, coexistence state maps, antenna phases, grant states, WLAN link modes, multi-role types, HID types, reset groups, policy IDs, RFK result, debug info masks, and run reasons/actions.
- `union btc_btinfo` overlays raw BT info bytes into profile/status bitfields for HFP/HID/A2DP/PAN, inquiry/page, RSSI, BLE, role-switch, active PAN/A2DP, HID slot/pair counts, bitpool, 3M rate, and sink status.

## Firmware Report And Command Flow

- `_send_fw_cmd()` is the common guarded H2C sender. It rejects zero/oversized payloads, rejects sends before WL coex init, and avoids sends while WL is in RF-off/LPS-RF-off. It updates H2C success/failure counters and uses `rtw89_fw_h2c_raw_with_hdr()`.
- `_parse_btc_report()` walks packed firmware report records with a 3-byte `type,len` header, stopping if lengths exceed the received buffer or the negotiated info buffer.
- `_chk_btc_report()` performs version-specific report validation and copy-in. It chooses the expected destination struct and length using `btc->ver` fields, updates `fwinfo.fw_subver`, sets common-info validity, records length mismatches, and updates runtime state for:
  - control reports: report-enable map, WL firmware/coex version, WL FW offload flag, grant values, BT counters, polluted counter diffs, RFK timeout, and H2C/C2H buffer mismatch checks;
  - TDMA/slot reports: sync checks against `dm->tdma_now` and `dm->slot_now`;
  - cycle-status reports: leak-AP detection, WL/BT slot drift, slot flood, cycle hang, W1/B1/E2G hang counters, and slot-request expansion for A2DP/P2P;
  - monitor-register reports: readback of BB grant mux and pre-AGC status for non-v7 monitor formats;
  - BT metadata reports: BT version, BT scan parameters, AFH maps, and BT device info.
- `_update_bt_report()` parses BT-side report payloads according to negotiated versions for BT firmware/coex version, scan windows, AFH maps, LE AFH maps, and A2DP device metadata.
- `rtw89_btc_fw_rpt_evnt_ver()` remaps legacy report type IDs when `fwevntrptl` is not version 1.
- `rtw89_btc_fw_rpt_ver()` maps higher-level report-enable requests to bit positions, with behavior dependent on firmware report-map version.
- `rtw89_btc_fw_en_rpt()` calculates the new report-enable bitmap, sends either v8-style or v1-style `SET_REPORT_EN`, and updates `fwinfo->rpt_en_map` only on successful H2C.
- `btc_fw_set_monreg()` validates chip monitor-register count against firmware format limits, builds v1/v7 monitor-register tables, sends `SET_MREG_TABLE`, and enables monitor reports.
- `rtw89_btc_fw_set_slots()` sends the full current slot table to firmware using either v7 TLV format or older counted flexible-array format.
- `_fw_set_drv_info()` dispatches driver-info H2Cs for init, role, ctrl, trx, RFK, TX power, FDDT, MLO, and OSI, selecting versioned helper functions based on `btc->ver`.

## Policy And Hardware Programming Flow

- `_set_policy()` first delegates policy construction to `chip->ops->btc_set_policy()` and then calls `_fw_set_policy()` to serialize changes to firmware.
- `_fw_set_policy()` records the action and policy in the DM step ring, resets `btc->policy_len`, appends changed TDMA and slot TLVs, toggles coex LPS control around PS-TDMA policies, sends `SET_CX_POLICY`, and commits `dm->tdma_now`/`dm->slot_now` on success.
- `_append_tdma()`, `_append_slot_v1()`, and `_append_slot_v7()` compare desired TDMA/slot state against current applied state unless `update_policy_force` is set, append only changed entries, and enforce `RTW89_BTC_POLICY_MAXLEN` for v7 slots.
- `rtw89_btc_set_policy()` is the legacy slot builder using `dm->slot.v1`; `rtw89_btc_set_policy_v1()` is the newer builder using little-endian slot helper accessors and more profile-aware table choices. Both choose cxtbl entries and slot durations for policy families `OFF`, `OFFB`, `OFFE`, `FIX`, `PFIX`, `AUTO`, `PAUTO`, `AUTO2`, and `PAUTO2`.
- `_set_gnt()` and `_set_gnt_v1()` program WLAN/BT grant states into `dm->gnt` and either immediately call MAC grant configuration or stage OSI output-source data. The v1 path also handles WLAN_ACT mux state.
- `_set_bt_plut()` programs BT polluted counters/priority lookup table per MAC/PHY, with a special `fwlrole == 8` path using `wl->pta_req_mac`.
- `_set_ant_v0()` and `_set_ant_v1()` select antenna/grant/PTA ownership behavior for power-on/init/WL-only/WL-off/2G/5G/2.5G/freerun/WL-RFK/BT-RFK phases. They skip redundant settings, BT RFK windows, and most WL RFK windows unless forced.
- `_set_ant()` selects v1 behavior for `RTL8922A`, otherwise v0.
- `_set_wl_tx_power()`, `_set_wl_rx_gain()`, `_set_bt_tx_power()`, and `_set_bt_rx_gain()` update RF coexistence limits and issue chip ops, scoreboard updates, or BT H2Cs as needed.
- `_set_rf_trx_para()` chooses RF parameter level from antenna type, link mode, BT profiles, RSSI levels, traffic direction, and FDDT state, applies WLAN/BT TX/RX gains, and toggles S1 standby through chip ops.
- `_set_btg_ctrl()` and `_set_wl_preagc_ctrl()` decide BB grant-mux and pre-AGC controls based on link mode, BT patch/enable state, profile count, TDMA state, DBCC/MLO layout, antenna type, firmware OSI support, and readback mismatch.
- `_set_wl_tx_limit()` iterates stations to apply or restore per-station TX time and retry limits when HFP/HID coexistence requires WLAN airtime limiting.
- `_set_bt_rx_agc()` and `_set_bt_rx_scan_pri()` publish BT high-LNA and scan RX priority state through scoreboard bits.
- `_wl_req_mac()` tracks which MAC/PTA source should own requests, updating OSI state or the BTC config register directly for older flows.

## State And Control Flow

- `_reset_btc_var()` clears requested state groups (`BTC_RESET_CX`, `BTINFO`, `CTRL`, `DM`, `MDINFO`), restores TDMA/slot defaults, clears policy buffers, initializes default TX limits, default RF control readbacks, default BT TX power descriptors, and version-dependent trace-step defaults.
- `_update_btc_state_map()` compresses WLAN scan/busy/linking flags plus BT inquiry/page status into coarse coexistence states such as `BTC_WSCAN_BSCAN` and `BTC_WBUSY_BNOSCAN`.
- `_check_freerun()` decides whether dedicated-antenna operation can run without TDMA arbitration, using antenna isolation, connect count, BT profile count, HID pair count, WL busy/RSSI, BT RSSI, and traffic direction.
- `_action_by_bt()` maps active BT profile combinations to action handlers for idle, HFP, HID, A2DP, sink, PAN, and combinations. It takes the freerun shortcut first.
- `_action_*()` helpers program antenna phase and policy for WL-only/init/off/freerun/BT WHQL/BT off/BT idle/specific BT profile mixes and WLAN link modes. The choice matrix changes behavior for shared versus dedicated antennas, scan/linking state, 4-way state, traffic direction, RFK, A2DP sink, PAN activity, and multi-role NOA.
- `_action_common()` runs after each policy decision to apply supporting controls: PTA request MAC, BTG/pre-AGC, TX limit, AFH info, BT RX AGC, RF TRX parameters, BT scan priority, BT version report enablement, init/radio report state, scoreboard writes, and OSI info H2Cs.
- `_run_coex()` is the central decision engine. It records the run reason, updates the state map, selects the active WLAN link mode according to `fwlrole`, observes manual/ignore/init/RF-off guards, clears transient DM flags, checks freerun, then prioritizes always-freerun, WL-only, WL-off/BT-only, init, BT-off, WHQL, WL RFK, scan/linking, and finally WLAN link mode. It stores the new `igno_bt` control bit and calls `_action_common()` on exit.
- `_update_dm_step()` stores reason/action/policy transitions in a ring buffer for later diagnostics.

## WLAN Role, MLO, DBCC, And Traffic State

- `_update_wl_info()`, `_update_wl_info_v1()`, `_update_wl_info_v2()`, `_update_wl_info_v7()`, and `_update_wl_info_v8()` convert per-port/per-link role records into firmware-version-specific role summaries and link modes.
- Older role versions classify by active `wl->link_info[]` ports, 2G/5G counts, DBCC state, role map, channel equality, and client presence on AP/GO. They downgrade AP/GO-only cases without clients to STA/no-link semantics to avoid overprotecting inactive P2P/AP roles.
- v7 adds richer channel definitions, role maps, client-count increase tracking, P2P 2G flags, BG/HE mode flags, high-5G channel flag, DBCC change accounting, and multi-role NOA classification.
- v8 uses role/link pairs (`rlink_info[role][mac]`) and supports MLO-aware link classification. `_update_wl_mlo_info()` queries MR channel-context info per HW band, derives MLO type, RF combination, path RF band, PTA request band, DBCC flags, and calls `_update_wl_link_mode()`. `_update_wl_non_mlo_info()` classifies non-MLO v8 layouts.
- `_chk_dbcc()` finds the 2G PHY, sets `dbcc_2g_phy` and PTA request band for v7/v8, and returns link mode for single-role, same-PHY two-role, or 2G+5G MCC cases.
- `_modify_role_link_mode()` adjusts v8 role mode for AP/GO without clients and derives multi-role type (`BTC_WLMROLE_*`) from role map and NOA.
- `rtw89_btc_ntfy_role_info()` builds `rtw89_btc_wl_link_info` from `rtwvif_link`, station capabilities, channel context, BSS timing, MAC address, and role state; stores it into the proper role-info array; updates role summaries; clears connection/4-way flags for relevant states; and reruns coexistence.
- `rtw89_btc_ntfy_wl_sta()` iterates stations atomically, updates per-link RSSI hysteresis, traffic level/direction, rate drop counts, DM TRX telemetry, global busy/direction/rssi summaries, and reruns coexistence on state changes.

## BT State And Scoreboard Flow

- `_read_scbd()` reads the MAC scoreboard when supported and increments BT scoreboard-read counters.
- `_write_scbd()` modifies cached WL scoreboard bits and marks them dirty; actual MAC write is performed in `_action_common()`.
- `_update_bt_scbd()` reads BT-owned scoreboard bits, updates BT enable, mailbox availability, WHQL mode, BTG type, A2DP existence, LNA constraint, RFK run/request, high-LNA RX, BT connect, and patch-code state. BT re-enable resets BT info, and status changes can trigger `_run_coex()`.
- `_update_bt_info()` parses raw BT info bytes into connection/profile state, inquiry/page/retry counters, RSSI level, BLE/RCU/HID type, relink/reinit/role-switch events, multi-link state, PAN/A2DP activity, HID slot/pair counts, A2DP bitpool/sink, 3M rate changes, and device-info work scheduling. It reruns coexistence after non-duplicate updates.
- `_update_bt_txpwr_info()` stores BT TX power descriptor reports when the expected 5-byte length is received.
- `_update_bt_rssi_level()` uses chip BT RSSI thresholds and hysteresis to derive a 0-4 BT RSSI level.
- `_set_bt_ignore_wlan_act()` sends firmware control for BT ignoring WLAN activity when BT info reports such behavior while WL is not RF-off.

## Notification Details

- Init notification resets all BTC state, marks initial control ignore, sets operating mode flags (`wl_only`, `bt_only`, RF off), runs chip RFE/init config, writes active/on/log scoreboard bits, validates PTA ownership, sends monitor-register and slot tables, sends init/control driver-info H2Cs, and runs coexistence.
- Poweroff and radio-state notifications update RF/LPS/busy state, scoreboard bits, report enablement, BT scoreboard refresh, chip init config on RF-on, TDMA instant-execute, previous RF/LPS snapshots, and rerun coexistence.
- Scan start/finish and switch-band notifications update scan status, scan PHY map, DBCC scan/real band state, firmware scan/DBCC info, TDMA instant-execute on finish, and rerun coexistence.
- Specific packet notifications set transient connecting or 4-way flags for DHCP/EAPOL, schedule `coex_act1_work` to clear them later, leave power-save mode for some packet work items, and rerun coexistence.
- RFK notification coordinates WL calibration with BT RFK request/run bits. `_chk_wl_rfk_request()` rejects WL RFK if BT RFK is active and not timed out; allowed starts set `BTC_WSCB_WLRFK`, queue a timeout work item, and rerun coexistence. `rtw89_btc_ntfy_wl_rfk()` polls the start path unless a previous timeout disables polling.

## Dependencies

- Header dependencies: `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, and `reg.h` provide most structs, enums, constants, register definitions, firmware helpers, chip ops, and debug utilities.
- Firmware helpers used here include `rtw89_fw_h2c_raw_with_hdr()`, `rtw89_fw_h2c_cxdrv_init*()`, `rtw89_fw_h2c_cxdrv_role*()`, `rtw89_fw_h2c_cxdrv_ctrl*()`, `rtw89_fw_h2c_cxdrv_trx()`, `rtw89_fw_h2c_cxdrv_rfk()`, and `rtw89_fw_h2c_cxdrv_osi_info()`.
- MAC/PHY/chip ops dependencies include scoreboard read/write, grant configuration, PTA control path, polluted-counter lookup configuration, TX time/retry control, BT/WL RF gain and power controls, BTG/pre-AGC controls, S1 standby, monitor registers, and BT RSSI conversion.
- mac80211/wiphy dependencies include station iteration, delayed work queue/cancel, RCU access to vif/link/station state, `lockdep_assert_wiphy()`, and power-save exit.
- MLO/DBCC classification depends on `rtw89_query_mr_chanctx_info()`, `rtwdev->mlo_dbcc_mode`, `rtwdev->dbcc_en`, per-vif `mac_idx`, and per-channel role data.

## Risks And Edge Cases

- Report parsing is highly version-dependent. A wrong `rtw89_btc_ver_defs[]` entry can cause length mismatches, invalid copies, disabled reports, or stale firmware state.
- `_parse_btc_report()` checks `index + 2 >= ver->info_buf` rather than only the received buffer; if `buf_len` and `ver->info_buf` diverge, validation relies on later length checks.
- Policy TLV construction for v1 slots does not show an explicit buffer-size check per appended slot in this chunk, unlike v7 slot appending.
- `_set_bt_afh_info_v1()` appears to assign `wl_afh->en/ch/bw` from zero-initialized `buf[]` rather than the computed `en/ch/bw`, and increments the channel-update counter only when `_send_fw_cmd()` returns nonzero. This may be intentional inverted semantics in surrounding code, but from this chunk it looks suspicious.
- `_set_wl_preagc_ctrl()` uses `rinfo_v7->dbcc_2g_phy` in the `role_ver == 8` branch instead of `rinfo_v8->dbcc_2g_phy`; visible chunk context suggests a likely typo unless aliased state is updated elsewhere.
- `rtw89_btc_ntfy_role_info()` sets `r.connected = MLME_LINKED` regardless of `state`, so disconnect/no-link semantics may depend on caller-side active/link teardown or later writes not visible here.
- RFK coordination can time out and set `rtwdev->is_bt_iqk_timeout`, after which start notifications skip polling and directly call `_ntfy_wl_rfk()`.
- Many state transitions assume the wiphy lock. Some public functions assert it, but others in this chunk do not, so correctness depends on caller context outside this chunk.
- Scoreboard writes are cached and flushed in `_action_common()`. Any early return from `_run_coex()` after `_write_scbd()` can delay or suppress hardware scoreboard updates unless another path flushes them.
- Shared versus dedicated antenna behavior, DBCC, MLO, firmware OSI, and report version branches create a broad state matrix with limited local validation.

## Unresolved Cross-Chunk References

- `_show_cx_info()` starts near line 8803 and continues past line 8849; later debug/show functions and public debug APIs are outside this chunk.
- String conversion helpers, debug formatters, and final version-recognition/preserve-BT-time/connection-RFK helpers listed by symbol search occur after this chunk and are not analyzed here.
- Definitions for `_slot_set()`, `_slot_set_le()`, `_slot_set_tbl()`, `_slot_set_type()`, `_slot_set_dur()`, BTC report structs, role structs, constants such as `BTC_BTINFO_*`, and many firmware enums are in `coex.h` or other headers.
- Chip-specific operations behind `rtwdev->chip->ops` are external and determine actual register writes, RFE setup, policy table helpers, RF gain/power behavior, and BT RSSI conversion.
- Firmware H2C helper implementations and C2H packet framing are external, so this chunk only shows how coexistence payloads are selected and dispatched.
- The per-file merged report must reconcile this chunk with later debug/show/report-recognition code to describe the complete `coex.c` debug interface and version-selection tail.
