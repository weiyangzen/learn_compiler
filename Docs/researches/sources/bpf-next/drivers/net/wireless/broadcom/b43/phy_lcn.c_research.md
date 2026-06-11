# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lcn.c

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lcn.c`
Purpose: LCN-PHY (single-stream 802.11n low-cost PHY) support, including radio 2064 bring-up, baseband init, channel setup, basic TX power setup, and rfkill ops.

Important symbols/configuration:
- Radio init/tuning: `b43_radio_2064_init`, `b43_radio_2064_channel_setup`.
- Baseband/setup helpers: `b43_phy_lcn_rev0_baseband_init`, `b43_phy_lcn_bu_tweaks`, `b43_phy_lcn_afe_set_unset`.
- Sensor/power helpers: `b43_phy_lcn_sense_setup`, `b43_phy_lcn_set_tx_gain`, `b43_phy_lcn_tx_pwr_ctl_init`.
- IIR filter loaders: `b43_phy_lcn_load_tx_iir_cck_filter`, `b43_phy_lcn_load_tx_iir_ofdm_filter`.
- Spur/channel path: `b43_phy_lcn_set_channel_tweaks`, `b43_phy_lcn_set_channel`, `b43_phy_lcn_txrx_spur_avoidance_mode`.
- Integration surface: `const struct b43_phy_operations b43_phyops_lcn`.

Dependencies:
- Includes `phy_lcn.h`, `tables_phy_lcn.h`, `main.h`.
- Uses BCMA chipcommon/PLL helpers, LCN table accessors, radio/PHY helpers, and generic MAC suspend/enable flows.

Integration role:
- Implements the LCN PHY backend and its init/channel/rfkill hooks.
- Programs 2.4 GHz tuning around radio 2064 and LCN-specific tables.
- Supplies only stub TX power recalc/adjust operations today.

Risks:
- Numerous `TODO`/`FIXME` placeholders in calibration, wait conditions, band support, and power control.
- `switch_channel` validates `new_channel` but then programs using the current chandef channel object, same caveat as HT.
- A lot of sequencing is copied from vendor logic with sparse explanation; failure handling is minimal.
- TX power control support is explicitly incomplete.

Study notes:
- Read `b43_phy_lcn_op_init` first; it is the shortest full bring-up path among these PHYs.
- Filter tables and per-rev tweaks are central to LCN behavior, more so than elaborate recalibration logic in this file.
