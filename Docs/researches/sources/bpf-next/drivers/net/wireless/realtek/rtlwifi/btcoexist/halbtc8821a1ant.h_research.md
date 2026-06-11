# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a1ant.h

Source group: `group-002860-96f86d7d5f8e`
Grouped report: `Docs/researches/groups/group-002860-96f86d7d5f8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtc8821a1ant.h`
- Purpose: declarations and state definitions for RTL8821A 1-antenna coexistence.
- Important symbols/configuration:
  - BT info bits `BT_INFO_8821A_1ANT_B_*` and helper macro `BT_INFO_8821A_1ANT_A2DP_BASIC_RATE`.
  - Enums for BT info source, BT status, Wi-Fi status classification, and coexistence algorithm.
  - `struct coex_dm_8821a_1ant` captures firmware state, TDMA parameters, cached coexist table values, backed-up Wi-Fi rate-control registers, algorithm selection, and counters like `arp_cnt`.
  - `struct coex_sta_8821a_1ant` tracks BT disable/link/profile state, power-state flags, packet-period counter, RSSI/retry fields, BT info buffers, and “Wi-Fi high priority task” state.
- Dependencies:
  - Depends on surrounding coexistence framework types/macros (`struct btc_coexist`, `BITx`, fixed-width ints, `struct seq_file`).
  - The implementation file assumes field names and enum values exactly as declared here.
- Integration role:
  - Exposes the 8821A-1ant event API through `ex_btc8821a1ant_*` prototypes, including init, lifecycle notifications, diagnostics, and debug control.
  - The header’s Wi-Fi status enum is mainly used as internal policy labels passed among helper functions in the C file.
- Risks:
  - Prototype duplication: `ex_btc8821a1ant_pnp_notify()` is declared twice at the end of the header.
  - `ex_btc8821a1ant_dbg_control()` is declared here but no implementation is visible in the provided C chunk, so this subset alone does not show where that ABI is satisfied.
  - As with the 8723B header, many fields are implicit cache/state-machine internals, so maintenance requires matching C-side reset behavior carefully.
- Study notes:
  - This header is a concise index to the implementation’s policy vocabulary: status, Wi-Fi phase, and coexistence algorithm names align closely with the main switch statements.
  - The backed-up ARFR/retry/AMPDU fields are a clue that 1-ant mode actively modifies core Wi-Fi transmit behavior, not just PTA/TDMA settings.
