# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ht.c

Source group: `group-002774-0b86aa7233cd`
Grouped report: `Docs/researches/groups/group-002774-0b86aa7233cd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ht.c`
Purpose: HT-PHY (802.11n) implementation for newer B43 hardware, especially BCMA-attached devices with radio 2059.

Important symbols/configuration:
- Radio 2059 init/tuning: `b43_radio_2059_init_pre`, `b43_radio_2059_init`, `b43_radio_2059_channel_setup`, `b43_radio_2059_rcal`, `b43_radio_2057_rccal`.
- RF/CCA/sample helpers: `b43_phy_ht_force_rf_sequence`, `b43_phy_ht_reset_cca`, `b43_phy_ht_tx_tone`, `b43_phy_ht_load_samples`, `b43_phy_ht_run_samples`, `b43_phy_ht_stop_playback`.
- RSSI/TSSI path: `b43_phy_ht_rssi_select`, `b43_phy_ht_poll_rssi`, `b43_phy_ht_tx_power_ctl_idle_tssi`, `b43_phy_ht_tssi_setup`.
- TX power control setup: `b43_phy_ht_tx_power_fix`, `b43_phy_ht_tx_power_ctl`, `b43_phy_ht_tx_power_ctl_setup`.
- Channel switching: `b43_phy_ht_spur_avoid`, `b43_phy_ht_channel_setup`, `b43_phy_ht_set_channel`.
- Integration surface: `const struct b43_phy_operations b43_phyops_ht`.

Dependencies:
- Includes `phy_ht.h`, `tables_phy_ht.h`, `radio_2059.h`, `main.h`.
- Uses HT table helpers (`b43_httab_*`), BCMA clock/PMU/PLL helpers, generic PHY/radio read/write helpers, and cfg80211 channel objects.

Integration role:
- Provides the HT PHY backend for BCMA-based B43 devices.
- Couples channel tables and radio programming with runtime power-control/TSSI setup.
- Handles both RF bring-up and per-core power/RSSI plumbing.

Risks:
- Multiple `TODO`/`FIXME` sites, especially around calibration meaning, mask validation, bandwidth handling, and TX power recalculation.
- `switch_channel` validates `new_channel` but then uses the current chandef channel pointer, so the actual programming depends on external chandef state being updated first.
- Many routines assume radio 2059; non-2059 paths mostly fail with `-ESRCH` or warnings.
- Sample/RF-sequence timeouts only log errors.

Study notes:
- Start with `b43_phy_ht_op_init`; it shows the whole bring-up sequence.
- For channel changes, read `b43_phy_ht_set_channel` with `b43_phy_ht_channeltab_e_*` data structures in mind.
- TX power code is more table-driven than G-PHY and tied to per-core SPROM power info.
