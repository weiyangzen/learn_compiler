# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/rf.c`
Purpose: RF6052-specific RF bandwidth and transmit-power programming, plus RF parameter-table loading.

Important symbols/configuration:
- `rtl8723e_phy_rf6052_set_bandwidth`: toggles RF channel/bandwidth register bits for 20 vs 40 MHz.
- `rtl8723e_phy_rf6052_set_cck_txpower` and `rtl8723e_phy_rf6052_set_ofdm_txpower`: compute BB tx-AGC register writes from efuse power levels, original offsets, regulatory mode, bandwidth, and dynamic high-power throttling.
- `rtl8723e_phy_get_power_base`, `get_txpower_writeval_by_reg`, `_rtl8723e_write_ofdm_power_reg`: staged helpers for building per-rate txpower words.
- `rtl8723e_phy_rf6052_config` / `_rtl8723e_phy_rf6052_config_parafile`: choose RF path count and load path A/B radio tables.

Dependencies:
- Consumes `rtlphy` state populated by `phy.c` and `hw.c` efuse parsing.
- Uses BB/RF accessors and `RTL8723E_RADIOA_1TARRAY` from `table.c`.

Integration role:
- Final hardware writer for tx power and RF radio initialization.
- Called from init and whenever txpower/channel state changes.

Risks:
- Regulatory behavior branches (`eeprom_regulatory` 0..3) materially change written values.
- Dynamic BT high-power reductions are applied as whole-word decrements, assuming byte-packed power indices remain valid.
- Only path A table exists in this subset; path B config path is structurally present but backed by same helper.

Study notes:
- Read after `phy.c` tx-power index preparation; this file turns cached power math into actual BB/RF register writes.
