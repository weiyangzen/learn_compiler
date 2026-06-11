# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.c`
Purpose: RTL8192SE RF6052 radio control and TX power programming.

Important symbols/configuration:
- `_rtl92s_get_powerbase()` derives OFDM/MCS power bases from EEPROM/efuse data, channel bandwidth, legacy-vs-HT diffs, and regulatory mode.
- `_rtl92s_set_antennadiff()` computes path-B minus path-A power delta and writes it into `RFPGA0_TXGAINSTAGE`.
- `_rtl92s_get_txpower_writeval_byregulatory()` applies regulatory policy `eeprom_regulatory` 0..3 and dynamic high-power overrides.
- `_rtl92s_write_ofdm_powerreg()` clamps per-byte TX power to `RF6052_MAX_TX_PWR` and protects 2T2R path-B from overflow/underflow.
- Public entry points are `rtl92s_phy_rf6052_set_ofdmtxpower()`, `rtl92s_phy_rf6052_set_ccktxpower()`, `rtl92s_phy_rf6052_config()`, `rtl92s_phy_rf6052_set_bandwidth()`.

Dependencies:
- Uses rtlwifi core state via `rtl_priv`, `rtl_phy`, `rtl_efuse`, `rtl_mac`.
- Programs BB/RF through `rtl_set_bbreg`, `rtl_set_rfreg`, `rtl92s_phy_query_bb_reg`, `rtl92s_phy_config_rf`.
- Consumes register constants from `reg.h` and RF limits from `rf.h`.

Integration role: this is the chip-specific calibration/programming layer beneath higher-level channel/bandwidth/power decisions in PHY/HW code.

Risks:
- Channel arrays are indexed with `chnl - 1`; invalid channel input would underflow.
- Regulatory behavior is encoded as raw integer cases with no enum typing.
- Dynamic TX power overrides replace calculated values with fixed patterns (`0x10101010` or `0x0`), so debugging throughput/power anomalies needs both DM and RF paths.

Study notes: read alongside EEPROM fields in `reg.h` and PHY helpers in `phy.c`; the main logic is “EEPROM power tables -> regulatory transform -> register writes”.
