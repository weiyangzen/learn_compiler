# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b2ant.h

Source group: `group-002860-96f86d7d5f8e`
Grouped report: `Docs/researches/groups/group-002860-96f86d7d5f8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8723b2ant.h`
- Purpose: public definitions for RTL8723B 2-antenna coexistence, including BT info bitfields, policy enums, persistent state structs, and driver entrypoint prototypes.
- Important symbols/configuration:
  - BT info bits: `BT_INFO_8723B_2ANT_B_*` encode profile/activity flags from BT C2H messages.
  - Thresholds: `BTC_RSSI_COEX_THRESH_TOL_8723B_2ANT`, `BT_8723B_2ANT_WIFI_RSSI_COEXSWITCH_THRES`, and `BT_8723B_2ANT_BT_RSSI_COEXSWITCH_THRES`.
  - Enums classify BT info sources, BT status, and coexistence algorithms; the `.c` file switches extensively on these values.
  - `struct coex_dm_8723b_2ant` stores firmware/software coexistence knobs, cached register/H2C state, algorithm selection, and LPS/RPWM state.
  - `struct coex_sta_8723b_2ant` stores observed BT/Wi-Fi runtime state, parsed C2H buffers, retry/RSSI data, scan density, CRC counters, and flags like `force_lps_on`.
- Dependencies:
  - Requires macros like `BITx`, integer types, `struct btc_coexist`, and `struct seq_file` from surrounding driver/kernel headers.
  - This header is consumed by the implementation file and likely by the generic coexistence dispatcher.
- Integration role:
  - Defines the ABI between the generic coexistence framework and the 8723B-2ant implementation through `ex_btc8723b2ant_*` function prototypes.
  - Struct field names are tightly coupled to the caching and debug/reporting logic in the `.c` file.
- Risks:
  - `pre_dec_bt_pwr_lvl` and `cur_dec_bt_pwr_lvl` are declared `bool` although the implementation uses numeric levels beyond 0/1; this is the clearest structural defect in the visible subset.
  - Many struct fields are policy-internal rather than hardware-neutral, so any layout changes can break assumptions across the C file’s cached-write logic.
- Study notes:
  - This header is best read alongside the `.c` file; most fields map directly to one decision path or one debug print.
  - The enum names give a compact outline of all coexistence modes the implementation knows about.
