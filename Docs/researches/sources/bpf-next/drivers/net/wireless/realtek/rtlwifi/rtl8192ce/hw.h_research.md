# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.h`
- Purpose: rtl8192ce hardware-layer declarations plus the channel-group helper.
- Important symbols: `rtl92c_get_chnl_group()` maps channel numbers into 3 EEPROM power groups; function prototypes expose init, EEPROM read, interrupt control, QoS/beacon programming, rate-table updates, radio GPIO checking, security, and BT coexist helpers.
- Dependencies: shared driver structs and enums from rtlwifi/mac80211.
- Integration role: external interface for `hw.c`, used from `sw.c` and other chip-specific modules.
- Risks: header is API-only; actual semantics depend on large stateful implementations in `hw.c`.
- Study notes: `rtl92c_get_chnl_group()` is important because it feeds EEPROM power-table expansion in `hw.c`.
