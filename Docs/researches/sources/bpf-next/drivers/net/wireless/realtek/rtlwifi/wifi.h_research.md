# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/wifi.h

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/wifi.h`
- Purpose: central shared header for the older `rtlwifi` driver stack, defining common constants, enums, state structs, ops tables, and inline register/helpers used across PCI/USB Realtek chip implementations.
- Important symbols: `struct rtl_priv` is the top-level per-device container; `struct rtl_hal_ops` and `struct rtl_intf_ops` are the main hardware/interface vtables; `struct rtl_hal_cfg` binds chip config, ops, module params, and register maps; `struct rtl_mac`, `rtl_phy`, `rtl_dm`, `rtl_efuse`, `rtl_ps_ctl`, `rtl_security` partition major runtime state.
- Hardware/config vocabulary is encoded here: `enum hardware_type`, `enum hw_variables`, `enum rtl_var_map`, `enum rtl_desc_rate`, RF/channel/band enums, WoWLAN reasons, power-save flags, beamforming/aggregation constants, EEPROM/tx-power table sizes.
- Dependencies: Linux core/mac80211 types (`struct ieee80211_hw`, `sta`, `vif`, `sk_buff`), USB/device APIs, bit helpers, and local `debug.h`. Many structs are ABI-like contracts between common code and chip-specific files.
- Integration role: this header is the contract layer between generic rtlwifi logic and per-chip HAL implementations. Inline helpers like `rtl_read_*`, `rtl_write_*`, `rtl_get_bbreg`, `rtl_set_rfreg`, `rtl_tx_skb_cb_info`, `rtl_find_sta` standardize access and assume ops/config tables are populated correctly.
- Risks: duplicated macro blocks near the top (`MASKBYTE*`, `MASKDWORD`, etc.) make drift easy; many large fixed-size arrays couple code to compile-time limits; packed structs/bitfields (`rtl_sta_info`, `aci_aifsn`, `p2p_ps_offload_t`) are layout-sensitive; `rtl_tx_skb_cb_info()` relies on `mac80211` driver-data storage size; numerous enum numeric values are externally meaningful for firmware/register programming.
- Study notes: read this as a schema file, not behavior. To understand any feature, trace from `rtl_priv` sub-struct to the matching `rtl_hal_ops` callback, then to the chipset file that fills that callback table.
