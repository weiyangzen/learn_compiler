# Chunk Research: chunk_c87c2d8225d8_0003

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 13828-22856

## Scope And Boundary

This chunk begins inside the NPHY transmit-gain table block. The first visible table is the tail of a prior array followed by additional static TX gain tables for high-power EPA and 2057 radio revisions. The chunk then covers most of the NPHY attach, table initialization, radio initialization, channel programming, RSSI selection, temperature sensing, and calibration helper code. It ends inside `wlc_phy_rssi_cal_nphy_rev2()`, after the routine has saved state and started VCM polling, but before its restore/cache path.

## APIs And Entry Points

- `wlc_phy_bist_check_phy()` validates PHY BIST signatures for NPHY revisions below 16 and returns success immediately for rev 16+.
- `wlc_phy_table_write_nphy()` and `wlc_phy_table_read_nphy()` are small exported wrappers around `wlc_phy_write_table_nphy()` and `wlc_phy_read_table_nphy()` using a local `struct phytbl_info`.
- `wlc_phy_nphy_tkip_rifs_war()` programs TX MAC holdoff/delay values for RIFS mode and mirrors the selected state into `pi->sh->_rifs_phy`.
- `wlc_phy_attach_nphy()` initializes NPHY software state, selects function pointers (`init`, `calinit`, `chanset`, `txpwrrecalc`), reads SROM power/FEM data, and declares hardware TX power-control capability when available.
- `wlc_phy_init_nphy()` is the central NPHY init path for this chunk. It downloads/initializes PHY tables, clears override registers, applies workarounds, configures digital filters, performs radio sequence transitions, initializes TX power control, runs or restores RSSI/IQ calibration, and applies spur/channel-specific workarounds.
- `wlc_phy_pa_override_nphy()`, `wlc_phy_stf_chain_upd_nphy()`, `wlc_phy_rxcore_setstate_nphy()`, `wlc_phy_rxcore_getstate_nphy()`, `wlc_phy_switch_radio_nphy()`, `wlc_phy_chanspec_set_nphy()`, `wlc_phy_antsel_init()`, `wlc_phy_classifier_nphy()`, `wlc_phy_force_rfseq_nphy()`, `wlc_phy_rssisel_nphy()`, `wlc_phy_poll_rssi_nphy()`, `wlc_phy_tempsense_nphy()`, and `wlc_phy_radio205x_vcocal_nphy()` are externally visible control/calibration helpers in this range.
- Static helpers include BPHY init, static/volatile table download, SROM TX power extraction, MIMO preamble setup, IPA/extPA digital filter programming, RF sequence table editing, RF control override mapping, gain-control workarounds, TSSI setup, TX power-control table setup, calibration save/restore, spur adjustments, radio pre/init/postinit paths for 2055/2056/2057, channel-to-frequency lookup, and RSSI calibration for rev3 plus the start of rev2.

## Control Flow

- Attach flow:
  - `wlc_phy_attach_nphy()` sets revision-dependent flags such as `phyhang_avoid`, spur workarounds, preamble override, TX/RX chain defaults, multiphase calibration state, gain-boost defaults, and `radio_is_on`.
  - It calls `wlc_phy_txpwrctrl_config_nphy()` to select `PHY_TPC_HW_ON` or `PHY_TPC_HW_OFF`, then reads SROM FEM and power-detector values through `wlc_phy_txpwr_srom_read_nphy()` and `wlc_phy_txpwr_srom_read_ppr_nphy()`.
- PHY init flow:
  - `wlc_phy_init_nphy()` asserts measurement hold when not scanning, applies chip/package board workarounds, computes whether internal TX IQ/LO calibration is usable, and calls `wlc_phy_tbl_init_nphy()`.
  - It clears PHY/RF override registers, sets baseline thresholds and timing registers, updates STF chain state, applies IPA/extPA filter coefficients, then calls `wlc_phy_workarounds_nphy()`.
  - It resets CCA, toggles PA override while forcing RF sequences, initializes BPHY tables for 2 GHz, disables hardware TX power control temporarily, fixes power, measures idle TSSI, programs power-control estimator/offset/gain tables, and restores selected RX core state.
  - It either runs RSSI calibration or restores cached RSSI calibration, then either performs IQ/LO calibration and saves it or restores a cached calibration.
  - It fills TX power-control IQ/LO coefficient regions, restores hardware TX power control state, reapplies TKIP/RIFS workaround, tunes TX LPF bandwidth, and applies spur workaround state.
- Workaround flow:
  - `wlc_phy_workarounds_nphy()` disables CCK classifier in 5 GHz and enables it in 2 GHz, optionally enters carrier-search avoidance, forces ADC IQ flip bits, and dispatches to rev7, rev3, or rev1 workaround families.
  - `wlc_phy_workarounds_nphy_gainctrl()` is the common gain-table selector. For rev7+ it delegates to 2057-specific routines; for rev3-6 it selects LNA/TIA/RFSEQ gain codes by PHY revision, radio revision, band, external LNA flags, and SROM `triso`; for rev0-2 it programs older HPF/gain tables and update-gain RF sequence entries.
- Radio/channel flow:
  - `wlc_phy_switch_radio_nphy()` chooses 2057 for rev7+, 2056 for rev3-6, and 2055 for older NPHY. Power-off behavior is only implemented for rev3-6 and rev8+ in this chunk.
  - `wlc_phy_chanspec_set_nphy()` resolves the channel table with `wlc_phy_chan2freq_nphy()`, updates the chanspec and MAC bandwidth, selects primary sideband bits, programs the appropriate radio table, then calls `wlc_phy_chanspec_nphy_setup()` for PHY bandwidth, classifier, spuravoid PLL, CCA reset, and spur workarounds.
- RSSI/temperature flow:
  - `wlc_phy_rssisel_nphy()` routes requested RSSI source (`NB`, `W1`, `W2`, `IQ`, TSSI, etc.) to RF/AFE registers using two separate paths for rev3+ and rev0-2.
  - `wlc_phy_poll_rssi_nphy()` saves RSSI/AFE/RF override state, selects the RSSI source, samples RSSI registers `nsamps` times, accumulates signed 6-bit lane values into four accumulators, packs a byte-per-lane return value, then restores all saved state.
  - `wlc_phy_tempsense_nphy()` uses different sequences for 2057/rev7+, 2056/rev3-6, and 2055/rev0-2. It saves radio/PHY state, uses IQ RSSI polling against temperature-sense configurations, computes a temperature estimate, restores saved registers/tables, and applies `pi->phy_tempsense_offset`.

## State And Data Mutated

- `struct brcms_phy` fields initialized or updated here include `phyhang_avoid`, spur workaround flags, `n_preamble_override`, `nphy_txrx_chain`, `phy_scraminit`, `nphy_rxcalparams`, `nphy_perical`, `mphase_cal_phase_id`, `mphase_txcal_numcmds`, `nphy_gain_boost`, `nphy_elna_gain_config`, `radio_is_on`, `nphy_txpwrindex[]`, `nphy_txpwrctrl`, `phy_5g_pwrgain`, `hwpwrctrl_capable`, SROM FEM fields, per-band power offsets, per-core power detector coefficients, idle TSSI, temperature thresholds, and calibration temperature delta.
- Calibration caches are populated/restored through `pi->rssical_cache` and `pi->calibration_cache`, with separate 2 GHz and 5 GHz slots and per-band chanspec validity markers (`nphy_rssical_chanspec_*`, `nphy_iqcal_chanspec_*`).
- Spur/temporary adjustment state is tracked through `nphy_anarxlpf_adjusted`, `nphy_noisevars_adjusted`, `nphy_saved_noisevars`, `nphy_crsminpwr_adjusted`, and `nphy_crsminpwr[]`.
- RX chain state is mirrored into `pi->sh->phyrxchain`; `wlc_phy_rxcore_setstate_nphy()` may also edit RFSEQ table entry 80+ and `pi->rx2tx_biasentry` when one RX core is disabled.
- Many routines save and restore PHY/radio registers around intrusive operations, especially RSSI polling, temperature sensing, TX gain calibration, RSSI calibration, and PA overrides.
- Static data in this chunk includes antenna-switch LUTs, TX gain tables, revision-specific gain arrays, RF sequence event/delay arrays, aux ADC settings, channel tables referenced by pointer, and digital filter coefficient tables defined in another part of the file.

## Dependencies

- Hardware access primitives: `read_phy_reg()`, `write_phy_reg()`, `mod_phy_reg()`, `or_phy_reg()`, `and_phy_reg()`, `read_radio_reg()`, `write_radio_reg()`, `mod_radio_reg()`, `or_radio_reg()`, `and_radio_reg()`, `WRITE_RADIO_REG2/3/4()`, `READ_RADIO_REG3()`, `bcma_read/write/mask/set*()`, and `wlapi_bmac_*()` calls.
- PHY/radio revision macros and chanspec helpers drive most branches: `NREV_GE/GT/LE/LT/IS`, `D11REV_IS`, `PHY_IPA`, `ISNPHY`, `CHSPEC_IS2G/5G/20/40`, `CHSPEC_CHANNEL`, `CHSPEC_BW`, `CHSPEC_SB_UPPER`, and `CHAN5G_FREQ`.
- SROM and board configuration dependencies include `pi->d11core->bus->sprom`, `pi->sh->boardflags`, `pi->sh->boardflags2`, `pi->sh->sromrev`, chip/package IDs, FEM fields, antenna availability, temp thresholds, and power detector coefficients.
- Table and register constants such as `NPHY_TBL_ID_*`, `RADIO_2055_*`, `RADIO_2056_*`, `RADIO_2057_*`, `MCTL_*`, `BPHY_*`, RFSEQ commands/status bits, RSSI selection constants, and power-table index constants are defined outside this chunk.
- Several called routines are outside this line range, including `wlc_phy_write_table_nphy()`, `wlc_phy_read_table_nphy()`, `wlc_phy_txpwr_apply_nphy()`, `wlc_phy_txpower_ipa_upd()`, `wlc_phy_txpwr_apply_nphy()`, `wlc_phy_txpwrctrl_enable_nphy()`, `wlc_phy_txpwr_fixpower_nphy()`, `wlc_phy_txpwr_index_nphy()`, `wlc_phy_tx_tone_nphy()`, `wlc_phy_stopplayback_nphy()`, `wlc_phy_est_tonepwr_nphy()`, `wlc_phy_rx_iq_coeffs_nphy()`, `wlc_phy_cal_txiqlo_nphy()`, `wlc_phy_cal_rxiq_nphy()`, `wlc_phy_get_tx_gain_nphy()`, `wlc_phy_cal_perical()`, `wlc_phy_cal_perical_mphase_restart()`, `wlc_phy_rssi_cal_nphy()`, and `wlc_phy_chanspec_radio_set()`.

## Risks And Fragile Areas

- The chunk is dominated by magic register/table constants. Incorrect revision, radio revision, band, or board-flag selection can silently program incompatible radio settings.
- Several routines temporarily override RF/AFE state and rely on complete restoration. Early returns after `WARN()` or timeout paths are present in calibration routines and can leave partial hardware state if callers do not reinitialize.
- `wlc_phy_chan2freq_nphy()` sets `*f = WL_CHAN_FREQ_RANGE_2G` on failure even though callers treat `freq` as MHz; current callers return on failure except `wlc_phy_get_chan_freq_range_nphy()`, which ignores the boolean and can classify a failed 5 GHz lookup as high-band due to the sentinel mismatch.
- `wlc_phy_rssisel_nphy()` and RF override helpers have separate rev7, rev3-6, and legacy register maps. Fields with unsupported masks set `addr = 0xffff`, but enable bits may still be changed before value writes are skipped.
- `wlc_phy_poll_rssi_nphy()` returns packed 8-bit lane values while also filling full accumulated `s32` sums. Callers must know whether they want the packed byte return or the accumulator buffer.
- TX power-control setup computes table entries from SROM coefficients and target power. Bad SROM coefficients, denominator edge cases, or unexpected `tx_power_max` values can skew all hardware TX power estimation tables.
- RX-core disable handling rewrites an RFSEQ command to `NOP` and later restores it using `pi->rx2tx_biasentry`; stale state across table reinitialization could restore the wrong entry if not reset elsewhere.
- The temperature-sense rev7 path saves register `0x345` but restores it from `RfctrlMiscReg5_save`, not a distinct `RfctrlMiscReg6_save` value in the visible code. This looks suspicious and should be checked against adjacent history or vendor source.
- `wlc_phy_chanspec_radio2056_setup()` indexes `regs_SYN_2056_ptr[0x49 - 2]` after revision selection. Unsupported radio revisions return earlier in radio init but this helper depends on a valid pointer from its local switch.
- `wlc_phy_init_nphy()` writes TX power gain tables from `tx_pwrctrl_tbl` without a visible null check after revision/radio selection. Unsupported combinations could dereference `NULL`.

## Unresolved Cross-Chunk References

- The TX gain table that starts before line 13828 is incomplete in this chunk; its name and selection context must be resolved from the previous chunk.
- Declarations of most static tables and constants used here, including `mimophytbl_info_*`, channel info arrays, radio register init arrays, digital filter coefficients, noise variance tables, and PAPD gain delta tables, are outside this chunk.
- The public wrapper `wlc_phy_rssi_cal_nphy()` is called in `wlc_phy_init_nphy()` but is not visible here; it presumably dispatches to `wlc_phy_rssi_cal_nphy_rev3()` or `wlc_phy_rssi_cal_nphy_rev2()`.
- `wlc_phy_rssi_cal_nphy_rev2()` continues past line 22856. This report covers only its setup, state save, power-up/selector setup, offset reset, and start of VCM polling; final offset computation, restoration, and cache update are unresolved in the next chunk.
- Several important calibration and TX power routines called from `wlc_phy_init_nphy()` are outside this range, so end-to-end calibration success criteria and cache lifetimes require cross-chunk review.
