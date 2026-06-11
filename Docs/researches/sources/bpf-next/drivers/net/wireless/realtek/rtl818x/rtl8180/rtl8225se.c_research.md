# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.c

Source group: `group-002854-096001ce2f86`
Grouped report: `Docs/researches/groups/group-002854-096001ce2f86_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.c`
Purpose: RF control for the RTL8225-SE radio attached to RTL8187SE/RTL8180-class hardware. It handles 3-wire RF register access, power/channel programming, and the full bring-up / shutdown sequence.

Important symbols/configuration:
- Large static tables drive hardware state: `RF_GAIN_TABLE`, `cck_ofdm_gain_settings`, `rtl8225se_chan`, `ZEBRA_AGC`, `OFDM_CONFIG`.
- `rtl8187se_three_wire_io()` is the low-level serial RF transaction engine using `SW_3W_*`, `SI_DATA_REG`, `rf_sw_config`, and `REG_ADDR1(0x84)`.
- `rtl8187se_rf_readreg()` / `rtl8187se_rf_writereg()` pack 4-bit RF addresses with 12-bit payloads.
- `rtl8225se_rf_init()` is the main sequencing routine: revision probe (`d_cut`), page 0/page 1 RF programming, gain table load, optional crystal calibration from `priv->xtal_*`, PHY/BB programming, and RF/BB enable.
- `rtl8225se_rf_set_channel()` maps mac80211 channel config to `rtl8225se_chan[]` and reapplies TX power through `rtl8225sez2_rf_set_tx_power()`.

Dependencies/integration:
- Uses mac80211 channel conversion and `struct ieee80211_hw`.
- Depends on `rtl8180.h`, `rtl8225se.h`, shared CSR/register macros from `rtl818x.h`, and platform I/O helpers like `rtl818x_ioread*`, `rtl818x_iowrite*`, `rtl8180_set_anaparam`.
- Exports `rtl8225se_ops` through `rtl8187se_detect_rf()` for higher-level driver selection.

Risks:
- Heavy reliance on undocumented magic constants and exact sleep/delay timing.
- Limited validation: unimplemented transaction lengths only log errors; channel indexing assumes valid 1..14 input.
- Read/write code casts raw byte buffers to `u16 *`/`u32 *`; this is hardware-driver style code but is alignment- and endianness-sensitive.

Study notes:
- The init path is best read as a staged script: RF page setup, gain loading, calibration, PHY tables, RF enable, initial gain.
- Channel power comes from `priv->channels[channel - 1].hw_value`, split into CCK low byte and OFDM high byte.
