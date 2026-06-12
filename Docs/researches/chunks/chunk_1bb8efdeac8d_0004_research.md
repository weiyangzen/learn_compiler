# Chunk Research: chunk_1bb8efdeac8d_0004

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 22857-28571

## Scope

This chunk covers a large N-PHY calibration and TX power-control section of `phy_n.c`. It begins inside the tail of `wlc_phy_rssi_cal_nphy_rev2()`, after RSSI calibration setup has already selected RSSI mode and initialized local state, and ends at the complete definition of `wlc_phy_stay_in_carriersearch_nphy()`.

The main areas covered are:

- RSSI calibration dispatch and RX-header RSSI computation.
- Sample-table tone generation/playback and playback cleanup.
- TX gain extraction and TX IQ/LO calibration setup, execution, coefficient persistence, and cleanup.
- IPA PAPD calibration setup, gain search, epsilon smoothing/offset programming, and recalibration trigger.
- RX IQ calibration for rev2 and rev3+ N-PHY paths, including radio/PHY setup, gain-control loops, RC sweep, IQ estimate, and compensation writes.
- Fixed/manual TX power index programming, SROM power-limit table derivation, and hardware TX power-control enable/disable.
- Carrier-search/deaf-mode helper used as a nesting guard around many register/table mutations.

## APIs and Entry Points

Externally visible functions in this chunk include:

- `wlc_phy_rssi_cal_nphy(struct brcms_phy *pi)`: selects rev3+ RSSI calibration or runs rev2 narrowband and wideband RSSI calibration modes.
- `wlc_phy_rssi_compute_nphy(struct brcms_phy *pi, struct d11rxhdr *rxh)`: extracts signed per-core RSSI from D11 RX status fields and merges according to `pi->sh->rssi_mode`.
- `wlc_phy_tx_tone_nphy(...)` and `wlc_phy_stopplayback_nphy(...)`: create/play sample tones and stop either sample playback or IQLO calibration playback.
- `wlc_phy_get_tx_gain_nphy(struct brcms_phy *pi)`: returns current target TX gain fields from RFSEQ state or TX power-control tables.
- `wlc_phy_est_tonepwr_nphy(...)`: estimates tone power through TSSI RSSI polling and TX power-control tables.
- `wlc_phy_cal_perical_nphy_run(struct brcms_phy *pi, u8 caltype)`: high-level periodic calibration orchestrator for TX IQ/LO, PAPD, RX IQ, RSSI, idle TSSI, coefficient setup, and save/restore.
- `wlc_phy_cal_txiqlo_nphy(...)`: performs TX IQ/LO calibration, either full or recalibration, including multiphase operation.
- `wlc_phy_rx_iq_coeffs_nphy(...)`, `wlc_phy_rx_iq_est_nphy(...)`, and `wlc_phy_cal_rxiq_nphy(...)`: RX IQ coefficient read/write, hardware IQ estimate, and rev-selecting RX IQ calibration wrapper.
- `wlc_phy_txpwr_fixpower_nphy(...)`: forces a fixed TX power index/gain into PHY/radio tables.
- `wlc_phy_ofdm_to_mcs_powers_nphy(...)`, `wlc_phy_mcs_to_ofdm_powers_nphy(...)`, and `wlc_phy_txpwr_apply_nphy(...)`: populate per-rate SROM max-power arrays from SROM offsets.
- `wlc_phy_txpower_recalc_target_nphy(...)`: recomputes target TX power tables and re-enables current TPC mode, with MAC PHY lock handling for D11 corerev 11/12.
- `wlc_phy_txpwr_idx_get_nphy(...)`, `wlc_phy_txpwr_papd_cal_nphy(...)`, `wlc_phy_txpwrctrl_enable_nphy(...)`, `wlc_phy_txpwr_index_nphy(...)`, and `wlc_phy_txpower_sromlimit_get_nphy(...)`: TX power index reporting, PAPD recal trigger, TPC mode control, manual per-core power-index programming, and SROM limit lookup.
- `wlc_phy_stay_in_carriersearch_nphy(...)`: nested helper that disables normal classifier/clip behavior and resets CCA while calibration code makes disruptive PHY/radio changes.

Important static helpers include sample-table loading/generation/running, TX power-control gain-table selection, IQ calibration gain parameter construction, TX/RX calibration radio and PHY setup/cleanup, PAPD helper routines `wlc_phy_a1_nphy()` through `wlc_phy_a4()`, RX calibration gain control, and pre-rev7 RC sweep.

## Control Flow

The chunk starts in the rev2 RSSI calibration tail. For each VCM candidate and result index, it polls RSSI, chooses the VCM closest to the target code, calculates rounded fine digital offsets, writes offsets with `wlc_phy_scale_offset_rssi_nphy()`, restores radio/PHY RSSI selectors, RF control state, classifier/clip state, and resets CCA. `wlc_phy_rssi_cal_nphy()` then dispatches to the rev3 path for `phy_rev >= 3`, or runs rev2 calibration for NB, W1, and W2 RSSI modes.

Tone playback is a three-stage flow. `wlc_phy_gen_load_samples_nphy()` computes a CORDIC tone buffer sized from channel bandwidth or DAC test mode, scales samples by `max_val`, and calls `wlc_phy_loadsampletable_nphy()` to pack 10-bit I/Q values into `NPHY_TBL_ID_SAMPLEPLAY`. `wlc_phy_runsamples_nphy()` optionally saves/modifies BB multiplier table entry 87, overrides LPF bandwidth control for rev7+, programs sample-count/loop/wait registers, starts either IQ mode or sample playback command mode, waits for RFSEQ activity to clear, and restores RFSEQ core-active override. `wlc_phy_tx_tone_nphy()` combines generation and execution; `wlc_phy_stopplayback_nphy()` stops playback or IQLO calibration, restores saved BB multiplier state, and releases any LPF override.

TX gain handling branches on hardware TPC state. When TPC is off, `wlc_phy_get_tx_gain_nphy()` reads RFSEQ table entries at `0x110` and decodes bitfields by PHY revision. When TPC is on, it reads current base indexes from PHY regs `0x1ed/0x1ee`, selects a TPC gain table according to IPA/non-IPA, band, PHY rev, radio rev, and external PA SROM flags, then decodes packed table fields into `struct nphy_txgains`. `wlc_phy_iqcal_gainparams_nphy()` turns that gain into calibration gain words and `ncorr[]` values; rev3+ paths use direct fields and default `0x79` correction values, while older revs look up `tbl_iqcal_gainparams_nphy`.

TX IQ/LO calibration is staged by `wlc_phy_cal_txiqlo_nphy()`. It enters carrier-search hold, temporarily disables `pi->phyhang_avoid` for rev4+, saves RFSEQ gains, computes per-core calibration gains, applies TX calibration radio/PHY setup, writes IQ/LO ladder tables as needed, starts a tone, seeds coefficient table entries from either saved best coefficients or zero start coefficients, then iterates a revision/fullcal-specific command list. For each command it sets `NPHY_N_GCTL`/`ncorr`, may zero DIQ start, runs the hardware command through register `0xc0`, copies result coefficients from table offset 96 back to offset 64, and records either final best coefficients or multiphase intermediate coefficients. Cleanup stops playback, clears IQLO command state, restores PHY/radio setup, restores RFSEQ gains, optionally runs the old TX IQ workaround, restores `phyhang_avoid`, and leaves carrier-search hold.

`wlc_phy_cal_perical_nphy_run()` is the high-level periodic calibration state machine. It exits early if muted, decides full versus partial calibration from `caltype`, channel changes, and override state, handles multiphase restart conditions, suspends MAC, enters PHY register access, snapshots original power indexes/gains at initial phases, turns TPC off, optionally initializes antenna selection, and either performs one-shot calibration or advances a multiphase state. The one-shot path runs precal TX gain for rev3+, TX IQ/LO calibration, optional IPA PAPD calibration, RX IQ calibration, calibration save, TX power-control coefficient setup, optional RSSI calibration, idle TSSI/power setup on first association/full override, and rev3+ VCO calibration. The multiphase path advances through INIT, TXPHASE0-5, PAPDCAL, RXCAL, RSSICAL, and IDLETSSI, honoring `radar_percal_mask` by setting `pi->nphy_rxcal_active`. At exit it restores TX gains/power indexes as needed, re-enables the saved TPC mode, exits PHY register access, and enables MAC.

PAPD calibration is driven by `wlc_phy_a4()`. It skips when `pi->nphy_papd_skip` is set, suspends MAC if necessary, enters carrier-search hold, records last calibrated TPC indexes and timestamps, disables TPC, writes scalar tables, clears epsilon tables, restores IPA TX digital filters, saves BB multiplier, and per core calls `wlc_phy_papd_cal_setup_nphy()`. The setup path is revision-specific: rev7+ uses 2057 RF control overrides and TX/RX coupler registers, while earlier rev3-6 uses 2056 RF overrides and feedback mixer/PA registers. It starts a 4 MHz tone and enables PAPD compensation on the active core. Gain search in `wlc_phy_a3_nphy()` repeatedly calls `wlc_phy_a2_nphy()` in gain-control mode, reads epsilon table entry 63, and searches until saturation changes or bounds are reached. `wlc_phy_a2_nphy()` runs the hardware PAPD capture with selected gain, BB multipliers, thresholds, table writes, optional smoothing through `wlc_phy_a1_nphy()`, and restoration of rev7 TX gain override. `wlc_phy_a4()` then computes per-core epsilon offsets from revision/band/gain delta tables, enables PAPD compensation, restores TX filters and TPC, and replays saved manual TX indexes when TPC was off.

RX IQ calibration has separate rev3+ and rev2 paths. The rev3+ path saves BB config and RFSEQ gains, applies per-core calibration RFSEQ gains, gets active RX core state, then for each RX core runs PHY and radio setup, optional RX IQ compensation calibration, optional RC sweep on pre-rev7 core 1 for cal types 1/2, cleanup, and RFSEQ reset. RC sweep is skipped entirely on rev7+, otherwise it programs 2056 TX/RX LPF RCCAL overrides, PHY filter registers, RF control overrides, measures reference and target tones, binary-searches RCCAL, clamps the result by bandwidth, writes the chosen LPC value, and restores saved state. The rev2 path uses 2055 coupling registers and a four-pass RX-gain search over LNA/HPF presets before calculating compensation. `wlc_phy_cal_rxiq_nphy()` forces cal type 0 on rev7+, then dispatches to rev3 or rev2 implementation.

TX power-control code has three related flows. `wlc_phy_txpwrctrl_enable_nphy()` turns TPC off by saving current indexes, zeroing portions of the core TX power-control tables, clearing enable bits in `0x1e7`, forcing AFE control override, and applying older IQ swap workarounds; when enabling, it writes adjusted power tables, sets TPC bits, applies 5G starting indexes, restores saved current indexes when valid, clears AFE overrides, and disables IPA RF power offset override bits. `wlc_phy_txpwr_index_nphy()` manually applies or restores a per-core TX power index by disabling TPC, reading packed gain/IQ/LO entries from table offsets 192/320/448, programming DAC gain, RFSEQ gain, BB multiplier, optional calibration coefficients, optional IPA RF power offset, and restoring the prior TPC state. `wlc_phy_txpwr_fixpower_nphy()` chooses default indexes from SROM/channel/revision, writes internal index state, decodes gain tables, and directly programs per-core fixed gain state.

SROM power limits are derived in `wlc_phy_txpwr_apply_nphy()`. It iterates 2G, 5G mid, 5G low, and 5G high groups, chooses the minimum per-core max power and corresponding OFDM/MCS offset arrays, converts nibbles to quarter-dBm-like max-rate entries by subtracting `2 * offset`, maps OFDM powers to MCS SISO and MCS powers back to OFDM CDD/SISO groups, applies CDD/STBC/BW40 offsets for rev3+, handles reinterpretation of 40 MHz MCS offsets or falls back to copying 20 MHz entries, and sets MCS32 from the 40 MHz CDD first rate. `wlc_phy_txpower_sromlimit_get_nphy()` later selects the proper computed array by channel frequency range.

## State Mutated

This chunk mutates many `struct brcms_phy` fields:

- Calibration timestamps and flags: `nphy_perical_last`, `nphy_txiqlocal_chanspec`, `nphy_txiqlocal_coeffsvalid`, `first_cal_after_assoc`, `nphy_rxcal_active`, `nphy_force_papd_cal`, `nphy_papd_last_cal`, `nphy_papd_recal_counter`, `nphy_papdcomp`, `nphy_anarxlpf_adjusted`.
- Multiphase state: `mphase_cal_phase_id`, `mphase_txcal_cmdidx`, `mphase_txcal_bestcoeffs`, `nphy_cal_target_gain`, `nphy_cal_orig_pwr_idx`, `nphy_cal_orig_tx_gain`.
- Saved register/table slots: `tx_rx_cal_radio_saveregs[]`, `tx_rx_cal_phy_saveregs[]`, `nphy_bb_mult_save`, `nphy_sample_play_lpf_bw_ctl_ovr`.
- TX/RX calibration results: `nphy_txiqlocal_bestc[]`, `nphy_papd_tx_gain_at_last_cal[]`, `nphy_papd_cal_gain_index[]`, `nphy_papd_epsilon_offset[]`, `nphy_rccal_value`, `nphy_rxcal_pwr_idx[]`.
- TX power-control state: `nphy_txpwrctrl`, `nphy_txpwr_idx[]`, `nphy_txpwrindex[]` subfields, `tx_srom_max_rate_2g[]`, `tx_srom_max_rate_5g_mid[]`, `tx_srom_max_rate_5g_low[]`, `tx_srom_max_rate_5g_hi[]`.
- Carrier-search nesting state: `nphy_deaf_count`, `classifier_state`, and `clip_state`.

It also writes a large number of PHY registers, radio registers, and PHY tables. Important tables include `NPHY_TBL_ID_SAMPLEPLAY`, `NPHY_TBL_ID_IQLOCAL`, `NPHY_TBL_ID_RFSEQ`, `NPHY_TBL_ID_AFECTRL`, `NPHY_TBL_ID_CORE1TXPWRCTL`, `NPHY_TBL_ID_CORE2TXPWRCTL`, `NPHY_TBL_ID_SCALARTBL0/1`, and `NPHY_TBL_ID_EPSILONTBL0/1`.

MAC/PHY access state is also affected: calibration paths suspend and enable the MAC, enter/exit PHY register access, set shared-memory CTS duration, apply `MCTL_PHYLOCK` for target power recalculation on D11 corerev 11/12, and use `wlapi_bmac_mhf()`/`wlapi_bmac_phyclk_fgc()` on older revisions.

## Dependencies

This chunk depends on earlier definitions and helpers in the same driver:

- Register/table access helpers: `read_phy_reg`, `write_phy_reg`, `mod_phy_reg`, `or_phy_reg`, `and_phy_reg`, `read_radio_reg`, `write_radio_reg`, `mod_radio_reg`, `or_radio_reg`, `and_radio_reg`, `READ_RADIO_REG2/3`, `WRITE_RADIO_REG2/3`, `wlc_phy_table_read_nphy()`, and `wlc_phy_table_write_nphy()`.
- Revision/channel helpers and constants: `NREV_*`, `D11REV_IS`, `CHSPEC_IS2G/5G/40`, `PHY_IPA`, `PHY_MUTED`, `PHY_CORE_*`, `RADIO_2055/2056/2057` register IDs, RF control override IDs, TXP rate constants, `WL_CHAN_FREQ_RANGE_*`, `PHY_TPC_*`, and calibration state enums.
- Calibration helpers outside this line range: `wlc_phy_rssi_cal_nphy_rev3()`, the setup portion of `wlc_phy_rssi_cal_nphy_rev2()`, `wlc_phy_poll_rssi_nphy()`, `wlc_phy_set_rssi_2055_vcm()`, `wlc_phy_scale_offset_rssi_nphy()`, `wlc_phy_rssisel_nphy()`, `wlc_phy_resetcca_nphy()`, `wlc_phy_clip_det_nphy()`, `wlc_phy_classifier_nphy()`, `wlc_phy_rfctrl_override_nphy()`, `wlc_phy_rfctrl_override_nphy_rev7()`, `wlc_phy_rfctrl_override_1tomany_nphy()`, `wlc_phy_rfctrlintc_override_nphy()`, `wlc_phy_force_rfseq_nphy()`, `wlc_phy_read_lpf_bw_ctl_nphy()`, `wlc_phy_precal_txgain_nphy()`, `wlc_phy_savecal_nphy()`, `wlc_phy_restore_tx_digi_filts_nphy()`, `wlc_phy_ipa_set_tx_digi_filts_nphy()`, `wlc_phy_ipa_restore_tx_digi_filts_nphy()`, `wlc_phy_txpwrctrl_coeff_setup_nphy()`, `wlc_phy_txpwrctrl_idle_tssi_nphy()`, `wlc_phy_txpwrctrl_pwr_setup_nphy()`, `wlc_phy_txpwr_limit_to_tbl_nphy()`, `wlc_phy_radio205x_vcocal_nphy()`, `wlc_phy_cal_perical_mphase_restart/reset()`, `wlc_phy_rxcore_getstate_nphy()`, `wlc_phy_rxcore_setstate_nphy()`, `wlc_phy_get_chan_freq_range_nphy()`, `wlc_phy_get_ipa_gaintbl_nphy()`, `wlc_phy_papd_decode_epsilon()`, `wlc_phy_nbits()`, and `wlc_phy_tx_iq_war_nphy()`.
- Static data tables defined elsewhere in or near this file: N-PHY TPC gain tables, IPA gain tables, PAPD scalar and gain-delta tables, PAD/PGA gain code lists, IQ calibration parameter tables, and RX calibration gain tables.
- Kernel/system services: `kmalloc`, `kmalloc_array`, `kmalloc_objs`, `kfree`, `GFP_ATOMIC`, `WARN`, `WARN_ON`, `SPINWAIT`, `udelay`, `mdelay`, `DIV_ROUND_CLOSEST`, `int_sqrt`, `abs`, `min`, `max`, `ARRAY_SIZE`, BCMA register access, and wlapi MAC/PHY shim calls.

## Risks and Edge Cases

Several helpers assume two N-PHY cores in loops using `core <= 1` or fixed two-element arrays, even where other code uses `pi->pubpi.phy_corenum`. That matches N-PHY hardware but is a migration risk if shared helpers are generalized.

Many calibration flows save state manually and have early returns or error returns that can bypass later cleanup. One notable example is `wlc_phy_cal_txiqlo_nphy()`: if the TX IQ calibration command times out and `WARN(... "HW error: txiq calib")` triggers, it returns `-EIO` inside the command loop before the later playback stop, PHY cleanup, RFSEQ restore, radio cleanup, `phyhang_avoid` restore, and carrier-search release. Any caller or refactor must account for this existing leak path.

`wlc_phy_stay_in_carriersearch_nphy(false)` blindly decrements `pi->nphy_deaf_count`; mismatched enable/disable calls can underflow the counter and prevent classifier/clip restoration. Because many nested helpers call it conditionally through `pi->phyhang_avoid`, changes to `phyhang_avoid` sequencing can break the nesting contract.

The sample-generation path uses `GFP_ATOMIC` allocations and silently returns zero or no-ops on allocation failure. Callers mostly convert zero samples to `-EBADE`, but `wlc_phy_loadsampletable_nphy()` can fail without propagating status to `wlc_phy_gen_load_samples_nphy()`, so a caller may proceed with playback registers even if table loading failed.

Packed bitfield extraction is revision-sensitive and mostly uses literal masks/shifts. Some expressions use broad masks such as `((1 << (32 - 16 + 1)) - 1)` assigned into `u16` destinations, relying on truncation and the packed table format. These are fragile under type-width or static-analysis cleanup.

Power-offset calculations subtract `2 * offset` from `u8` SROM max-power entries without explicit underflow checks. The original SROM data is expected to be sane, but malformed SROM fields could wrap values.

RX IQ compensation math can take `int_sqrt()` of `b` after subtracting `a * a`. There is no explicit negative check before casting to unsigned long, so unusual IQ estimates may produce nonsensical compensation instead of a clean error.

Several functions write both core registers using expressions like `(0 == PHY_CORE_0) ? 0x297 : 0x29b` and `(1 == PHY_CORE_0) ? 0x297 : 0x29b`. These are compile-time core-address selectors but read like runtime conditions and are easy to mis-edit.

`wlc_phy_rxcal_radio_setup_nphy()` appears to use `tx_rx_cal_radio_saveregs[2]` when computing `offtune_val` in pre-radiorev-5 branches, but `[2]` is only saved in the `radiorev >= 5` block immediately above. This may be unreachable for affected radio revisions or an inherited bug; it needs cross-checking against surrounding hardware support assumptions.

`wlc_phy_txpwrctrl_enable_nphy()` updates `pi->nphy_txpwrctrl` only for `PHY_TPC_HW_OFF` and `PHY_TPC_HW_ON`, but the subsequent control flow treats any non-off `ctrl_type` as an enable path. Unknown control values therefore do not update the state field but still program tables/registers with `ishw = 0`, which is a behavioral trap if new TPC modes are added.

## Unresolved Cross-Chunk References

The beginning of the line range is inside `wlc_phy_rssi_cal_nphy_rev2()`, so the source of `target_code`, saved RSSI/radio state arrays, classifier state, clip state, PD masks, and initial RSSI selector setup must be resolved from the previous chunk.

`wlc_phy_rssi_cal_nphy_rev3()` is only called here; its implementation and how its saved state differs from the rev2 tail are outside this chunk.

`wlc_phy_get_ipa_gaintbl_nphy()`, all static gain/code/PAPD tables, and SROM population fields are referenced but not defined in this range. Correct TX gain, PAPD offset, and SROM max-power behavior depends on those tables and on attach-time SROM parsing.

The multiphase calibration state machine depends on constants and reset/restart helpers not visible here, including `MPHASE_CAL_STATE_*`, `wlc_phy_cal_perical_mphase_restart()`, and `wlc_phy_cal_perical_mphase_reset()`.

MAC/PHY locking assumptions depend on callers and surrounding driver state. This chunk suspends/enables MAC and enters/exits PHY register access in `wlc_phy_cal_perical_nphy_run()`, while many lower helpers assume their caller already serialized hardware access.

The report ends exactly at `wlc_phy_stay_in_carriersearch_nphy()`. Any subsequent callers, exported symbol use, and integration with the rest of the N-PHY driver are outside this chunk.
