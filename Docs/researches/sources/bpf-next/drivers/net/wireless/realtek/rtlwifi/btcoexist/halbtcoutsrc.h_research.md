# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtcoutsrc.h

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/halbtcoutsrc.h`
- Purpose: shared coexistence interface/ABI for rtlwifi and chip-specific coexist implementations.
- Important symbols/configuration: common enums/macros for RSSI states, notify types, power-save types, antenna roles, BT MP opcodes, and the central structs `btc_coexist`, `btc_bt_info`, `btc_stack_info`, `btc_bt_link_info`, `wifi_only_cfg`.
- Dependencies/integration: every coexist implementation in this subset consumes this header; `btc_coexist` is the function-pointer hub that lets chip code stay generic over bus and register access.
- Risks: large ad hoc API surface with many numeric enum contracts and magic semantics; correctness depends on all producers and consumers agreeing on these values.
- Study notes: this header is the best reference for cross-file ownership: what state lives in common core vs. chip-specific code, and which callbacks can be issued.
