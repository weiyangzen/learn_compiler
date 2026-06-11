## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_g.c`
Purpose: main legacy B43 G-PHY implementation for 802.11g-era hardware, covering init, channel switching, TX power control, LO/NRSSI calibration, interference mitigation, and rfkill/channel ops.

Important symbols/configuration:
- Static calibration/data tables: `b43_tssi2dbm_g_table`, `b43_radio_channel_codes_bg`.
- TX power path: `b43_set_txpower_g`, `b43_gphy_tssi_power_lt_init`, `b43_gphy_gain_lt_init`, `b43_gphy_op_recalc_txpower`, `b43_gphy_op_adjust_txpower`.
- NRSSI path: `b43_calc_nrssi_offset`, `b43_calc_nrssi_slope`, `b43_calc_nrssi_threshold`, `b43_nrssi_*`.
- Interference mitigation: `_stack_save/_stack_restore`, `b43_radio_interference_mitigation_enable/disable`.
- Radio/PHY init: `b43_radio_init2050`, `b43_phy_initb5`, `b43_phy_initb6`, `b43_phy_initg`, `b43_phy_init_pctl`.
- Integration surface: `const struct b43_phy_operations b43_phyops_g`.

Dependencies:
- Relies heavily on `b43.h`, `phy_g.h`, `phy_common.h`, `lo.h`, `main.h`, `wa.h`.
- Uses shared driver helpers for MMIO/PHY/radio/SHM/table access, dummy transmissions, MAC suspend/enable, board/SPROM flags, and LO calibration.
- Behavior is keyed by `phy->rev`, `phy->analog`, `phy->radio_ver/rev`, board vendor/type, and SPROM PA/TSSI/max-power fields.

Integration role:
- This is the concrete ops backend for classic G-PHY devices.
- It bridges board/SPROM data into runtime attenuation/TSSI state and firmware-visible SHM/OFDM tables.
- Periodic hooks (`pwork_15sec`, `pwork_60sec`) maintain ACI/LO/NRSSI state after init.

Risks:
- Very stateful register save/restore flows; calibration code touches many PHY/radio registers and is error-prone if interrupted.
- Dense revision-specific branching; behavior differs materially across revs/radios.
- Several explicit `TODO`/`FIXME` paths remain, especially ACI periodic work and some TX/NRSSI comments.
- Magic constants dominate; correctness depends on undocumented hardware sequencing and timing (`udelay/msleep`).

Study notes:
- Best entry path is `b43_gphy_op_allocate` -> `prepare_structs` -> `prepare_hardware` -> `b43_phy_initg`.
- For power control, trace SPROM ingestion in `b43_gphy_init_tssi2dbm_table` and adjustment flow through `recalc_txpower`.
- For legacy RF bring-up, `b43_radio_init2050` is the key calibration routine.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_g.h`
Purpose: register/macro/structure definitions for G-PHY support; this is the state contract used by `phy_g.c` and generic PHY code.

Important symbols/configuration:
- Register definitions for CCK and extended G PHY blocks such as `B43_PHY_PGACTL`, `B43_PHY_RFOVER`, `B43_PHY_ANALOGOVER`, `B43_PHY_LO_MASK`.
- Helper feature macros: `has_tx_magnification(phy)`, `has_loopback_gain(phy)`.
- Attenuation data types: `struct b43_rfatt`, `struct b43_bbatt`, plus list wrappers and compare helpers.
- TX control bit definitions: `B43_TXCTL_PA3DB`, `B43_TXCTL_PA2DB`, `B43_TXCTL_TXMIX`.
- Core runtime state: `struct b43_phy_g`, including ACI flags, radio-off context, TSSI/NRSSI state, attenuation deltas, LO control pointer, interference stack, and OFDM table address cache.

Dependencies:
- Includes `phy_a.h` for OFDM/A-PHY register definitions and `phy_common.h` transitively through users.
- `struct b43_phy_g` depends on external `struct b43_txpower_lo_control`.

Integration role:
- Defines the per-device state block behind `dev->phy.g`.
- Provides the register namespace and feature predicates that `phy_g.c` uses for hardware sequencing.
- Exposes `b43_phyops_g` and a few G-PHY helper prototypes.

Risks:
- `struct b43_phy_g` is large and mutable; many fields are implicit state machines rather than self-validating types.
- `interfstack` is an untyped packed array with a FIXME comment; misuse would be hard to detect.
- Many fields are sentinel-driven (`0xFFFF`, `0xFF`, `-1000`) rather than strongly modeled.

Study notes:
- Treat this header as the map for `phy_g.c`: register groups plus the lifetime/state layout.
- The compare helpers and feature macros are small but important branch points in TX power logic.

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

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ht.h`
Purpose: HT-PHY register definitions, small channel-table structs, and runtime state for `phy_ht.c`.

Important symbols/configuration:
- HT baseband/control registers like `B43_PHY_HT_BBCFG`, `B43_PHY_HT_CLASS_CTL`, `B43_PHY_HT_TSSIMODE`, `B43_PHY_HT_TXPCTL_*`, RSSI registers, RF sequence registers, AFE control registers.
- Bit definitions for classifier enable flags, TX power control enable bits, idle-TSSI/target-power field shifts, and RF sequence triggers.
- `struct b43_phy_ht_channeltab_e_phy` holds the per-channel PHY bandwidth register set.
- `struct b43_phy_ht` stores RF control snapshots, TX power control enable/index state, saved BB multipliers, and idle TSSI samples.

Dependencies:
- Includes `phy_common.h`; users also depend on radio/table headers for the rest of the HT programming model.

Integration role:
- Supplies the register ABI and runtime state block `dev->phy.ht`.
- Encodes the per-core power-control register layout consumed by `phy_ht.c`.

Risks:
- Register naming is good, but many fields still rely on undocumented semantics from vendor behavior.
- Runtime state is compact but partially cache-like (`tx_pwr_idx`, `bb_mult_save`), so stale values matter.

Study notes:
- This header is the minimum reference needed to follow `phy_ht.c`; most logic is register choreography against these symbols.
- The TX power control field macros are especially important for understanding HT power setup.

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

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lcn.h`
Purpose: minimal LCN-PHY register and state definitions.

Important symbols/configuration:
- Register definitions for AFE control, RF control blocks, and LCN table access: `B43_PHY_LCN_AFE_CTL1/2`, `B43_PHY_LCN_RF_CTL1..7`, `B43_PHY_LCN_TABLE_ADDR/DATA*`.
- `struct b43_phy_lcn` tracks hardware power-control capability flags and current TX power index.
- Exposes `b43_phyops_lcn`.

Dependencies:
- Includes `phy_common.h`.

Integration role:
- Provides the register namespace and state layout required by `phy_lcn.c`.
- Defines the small `dev->phy.lcn` payload used during init/rfkill/power setup.

Risks:
- State is intentionally sparse; much operational state lives only in hardware or transient locals in `phy_lcn.c`.
- Capability fields (`hw_pwr_ctl`, `hw_pwr_ctl_capable`) matter, but the implementation currently does little with full HW power control.

Study notes:
- This header is mostly a thin binding layer; the interesting behavior lives in `phy_lcn.c`.
- Useful as a checklist of which RF/AFE blocks LCN code directly manipulates.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_lp.c`
Purpose: LP-PHY implementation for 802.11a/g low-power hardware, handling SPROM-derived power limits, baseband/radio init for radios 2062/2063, RC/IQ calibration, channel tuning, antenna, and partial TX power control.

Important symbols/configuration:
- SPROM/power ingestion: `lpphy_read_band_sprom`.
- Baseband/table init: `lpphy_table_init`, `lpphy_baseband_rev0_1_init`, `lpphy_baseband_rev2plus_init`, `lpphy_baseband_init`.
- Radio init/tuning: `lpphy_2062_init`, `lpphy_2063_init`, `lpphy_b2062_tune`, `lpphy_b2063_tune`, `lpphy_radio_init`.
- RC/IQ calibration: `lpphy_rev0_1_rc_calib`, `lpphy_rev2plus_rc_calib`, `lpphy_rx_iq_cal`, `lpphy_calibration`.
- TX power plumbing: `lpphy_set_tx_power_control`, `lpphy_tx_pctl_init_hw/sw`, `lpphy_set_tx_power_by_index`, `lpphy_pr41573_workaround`.
- Tone/sample helpers: `lpphy_start_tx_tone`, `lpphy_stop_tx_tone`, `lpphy_rx_iq_est`.
- Integration surface: `const struct b43_phy_operations b43_phyops_lp`.

Dependencies:
- Includes `main.h`, `phy_lp.h`, `phy_common.h`, `tables_lpphy.h`, plus `linux/cordic.h`.
- Uses SSB-only PMU/chipco helpers, LP table helpers, radio definitions for 2062/2063, and generic B43 PHY/radio/MMIO helpers.

Integration role:
- This is the LP PHY backend for SSB devices.
- It converts SPROM calibration/power metadata into live gain tables, channel-dependent radio programming, and TX/RX compensation state.
- Provides the most elaborate software calibration flow among the files shown.

Risks:
- Very calibration-heavy and hardware-sequence-sensitive; many routines assume exact timing and side effects.
- Large amounts of vendor-derived magic constants and table data with explicit SPEC/FIXME comments.
- Some power-control paths are incomplete or marked TODO; HW-vs-SW TX power support is not fully settled.
- Several workarounds preserve/restore lots of state (`PR41573`, RC calib), increasing regression risk.

Study notes:
- Follow `b43_lpphy_op_init` as the top-level narrative: SPROM -> baseband -> radio -> RC calib -> channel 7 -> TX power init -> calibration.
- Compare rev `<2` vs `>=2` branches early; LP code is effectively two implementations sharing one file.
- Channel tuning is table-driven; calibrations then refine analog/RX/TX behavior around that baseline.
