# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.h

Source group: `group-002890-ca1407b26e7a`
Grouped report: `Docs/researches/groups/group-002890-ca1407b26e7a_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/coex.h`

- Purpose: public coexistence header for the `rtw89` Wi-Fi/Bluetooth arbitration layer. It defines the coexistence state model, work cadences, register/bitfield constants, mailbox IDs, policy-facing enums, and helper APIs used by the rest of the driver.
- Important symbols/configuration: `BTC_H2C_MAXLEN`, `BTC_TLV_SLOT_ID_LEN_V7`, RFK bitfield masks (`BTC_RFK_PATH_MAP`, `BTC_RFK_PHY_MAP`, `BTC_RFK_BAND_MAP`), scheduled work periods (`RTW89_COEX_*_WORK_PERIOD`), coexistence mode/state enums (`btc_mode`, `btc_rfctrl`, `btc_lps_state`, `btc_role_state`), feature/workaround flags (`btc_chip_feature`, `btc_wa_type`, `btc_3cx_type`), and BB/ZB coexistence register definitions such as `R_BTC_BB_BTG_RX` and `R_BTC_ZB_COEX_TBL_*`.
- API surface: the `rtw89_btc_ntfy_*()` prototypes are the notification entry points from core MAC/PHY events into coexistence logic; `rtw89_btc_c2h_handle()` and `rtw89_btc_dump_info()` expose firmware-to-host handling and diagnostics; `rtw89_btc_set_policy*()` and `rtw89_coex_recognize_ver()` suggest per-firmware-policy/version selection.
- Inline helpers: `rtw89_btc_phymap()` and `rtw89_btc_path_phymap()` pack RF path, PHY, and current band into a compact byte for RFK/coex messages; `rtw89_coex_query_bt_req_len()` returns the cached BT-request slot length; `_slot_set*()` abstract slot layout differences between coexistence table format versions `fcxslots == 1` and `fcxslots == 7`, writing little-endian duration/table/type fields into versioned DM slot storage.
- Dependencies/integration: depends on `core.h` for `struct rtw89_dev`, channel lookup (`rtw89_chan_get()`), RF path/PHY enums, and the `rtw89_btc`/versioned slot layout definitions. The rest of the driver calls these interfaces from scan, association, RF calibration, power, and packet paths.
- Risks/study notes: slot helpers do no bounds checking on `sid` and assume `btc->ver->fcxslots` is one of the handled layouts; `rtw89_coex_query_bt_req_len()` ignores `phy_idx` in the visible code, so per-PHY BT timing is not represented here; RSSI helper macros encode a state-machine convention (`LOW/HIGH/STAY_*`) that matters when tracing coexistence decisions.
