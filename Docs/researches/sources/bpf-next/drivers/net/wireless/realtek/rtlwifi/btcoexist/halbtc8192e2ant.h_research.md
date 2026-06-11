# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8192e2ant.h

Source group: `group-002859-e675cdbc65a0`
Grouped report: `Docs/researches/groups/group-002859-e675cdbc65a0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8192e2ant.h`

- Purpose: public definitions for the RTL8192E 2-antenna coexistence module.
- Important symbols/configuration: BT info bit masks (`BT_INFO_8192E_2ANT_B_*`) define the C2H payload layout; `BTC_RSSI_COEX_THRESH_TOL_8192E_2ANT` is the RSSI hysteresis tolerance; enums define BT info source, BT status, and coexistence algorithm IDs; `struct coex_dm_8192e_2ant` stores current/previous firmware, software, and algorithm decisions; `struct coex_sta_8192e_2ant` stores live parsed BT/Wi-Fi state and counters.
- Dependencies: this header assumes common coexistence types/macros (`BIT*`, `u8/u16/u32`, `struct btc_coexist`, `struct seq_file`) are provided by shared driver headers.
- Integration role: it is the ABI surface between generic coexist handling and the 8192E-specific implementation via `ex_btc8192e2ant_*` notifications and debug APIs.
- Risks: the DM struct is large and stateful, with many `pre_`/`cur_` pairs that must stay coherent with the `.c` logic; the header declares `ex_btc8192e2ant_stack_operation_notify()` but no implementation is visible in the provided source, so consumers need to verify it exists elsewhere.
- Study notes: read the enums together with `btc8192e2ant_action_algorithm()` and `display_coex_info()` in the `.c` file; they are the fastest way to map raw BT info bits into policy and debug output.
