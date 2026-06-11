## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`

This chunk is the core N-PHY hardware bring-up and calibration path for Broadcom `brcmsmac`. It is dominated by radio/PHY register programming, static gain tables, channel-specific setup, workarounds, RSSI/TSSI/temperature calibration, and transmit power control table construction.

Important visible symbols include transmit-gain tables such as `nphy_tpc_txgain_HiPwrEPA`, `nphy_tpc_txgain_epa_2057rev3`, `nphy_tpc_txgain_epa_2057rev5`, `nphy_tpc_5GHz_txgain_rev3/rev4/rev5`, and `nphy_tpc_5GHz_txgain_HiPwrEPA`. These are 128-entry hardware table payloads selected by PHY revision, radio revision, band, internal/external PA, and SROM FEM fields. Small antenna-switch LUTs feed `wlc_phy_tbl_init_nphy()` for NREV >= 7 and older volatile table variants.

Major initialization flow:
- `wlc_phy_attach_nphy()` sets feature flags, calibration mode, default chain/preamble state, function pointers, and reads SROM power/FEM data.
- `wlc_phy_init_nphy()` is the main N-PHY initialization sequence: table load, register reset, chain setup, IPA/extPA filter setup, hardware workarounds, RF sequence forcing, BPHY init for 2.4 GHz, TX power setup, RSSI/IQ calibration restore or run, TX power coefficient setup, TKIP/RIFS timing workaround, TX LPF bandwidth, and spur workarounds.
- `wlc_phy_switch_radio_nphy()` dispatches radio power-on/off paths for 2055, 2056, and 2057 radios.
- `wlc_phy_chanspec_set_nphy()` maps channel to radio table data, programs radio PLL/tuning registers, updates bandwidth/primary-sideband state, and applies spur avoidance.

Important dependencies are mostly hardware-facing helpers/macros defined elsewhere: `read_phy_reg`, `write_phy_reg`, `mod_phy_reg`, `read_radio_reg`, `write_radio_reg`, `WRITE_RADIO_REG*`, `wlc_phy_write_table_nphy`, `wlc_phy_read_table_nphy`, `bcma_*`, `wlapi_*`, `NREV_*`, `CHSPEC_*`, `PHY_IPA`, `D11REV_IS`, board flag constants, and many static table definitions not shown. The code relies heavily on `struct brcms_phy`, `struct brcms_phy_pub`, SSB SPROM data, BCMA chipcommon/D11 register access, and table IDs such as `NPHY_TBL_ID_RFSEQ`, `NPHY_TBL_ID_AFECTRL`, `NPHY_TBL_ID_CORE1TXPWRCTL`, and `NPHY_TBL_ID_NOISEVAR`.

Calibration and power-control roles:
- `wlc_phy_txpwr_srom_read_nphy()` and `_ppr_nphy()` decode SROM FEM, antenna, thermal, and power detector fields into `pi`.
- `wlc_phy_txpwrctrl_idle_tssi_nphy()` measures idle TSSI using generated tone playback.
- `wlc_phy_txpwrctrl_pwr_setup_nphy()` builds per-core power-estimation tables from detector coefficients and writes limit/offset tables.
- `wlc_phy_precal_txgain_nphy()`, `wlc_phy_cal_txgainctrl_nphy()`, `wlc_phy_savecal_nphy()`, and `wlc_phy_restorecal_nphy()` manage TX IQ/LO calibration state.
- `wlc_phy_rssisel_nphy()`, `wlc_phy_poll_rssi_nphy()`, and the visible beginning of RSSI calibration code switch RSSI sources, sample registers, compute offsets, and cache calibrated values.

Hardware workaround code is extensive and revision-specific. `wlc_phy_workarounds_nphy()` dispatches to rev1, rev3, or rev7 paths. These adjust RF sequences, gain tables, noise variance tables, comparator weights, AUX ADC tables, PA/LNA settings, PLL/spur behavior, and chip/radio-specific bias values. `wlc_phy_rfctrl_override_nphy()` and `_rev7()` encode many field-to-register mappings for RF override control; `_1tomany_nphy()` composes higher-level override commands for rev7 hardware.

Risks and sharp edges:
- The code is dense with magic register addresses and literal bit masks; correctness depends on exact hardware revision matching.
- Several paths save and restore many PHY/radio registers manually. Any missed restore can leave calibration, RSSI muxing, or RF override state corrupted.
- `wlc_phy_init_nphy()` can select `tx_pwrctrl_tbl` through many revision/radiorev branches; unsupported combinations could leave a null table pointer before table writes.
- Table writes assume fixed lengths and struct layouts, including casts from channel-info fields to `struct nphy_sfo_cfg`.
- Calibration routines use `SPINWAIT`, `udelay`, `mdelay`, and warning-only hardware timeout handling, so failures may degrade radio state rather than cleanly aborting.
- Some routines temporarily suspend MAC or force PHY clocks; callers must respect sequencing and concurrency assumptions.

Study notes: read this chunk as hardware orchestration rather than general algorithmic C. The key pattern is “select revision/band-specific constants, write PHY/radio tables/registers, force RF sequence, calibrate, cache state.” To understand behavior, track the axes `phy_rev`, `radiorev`, `radio_chanspec`, `PHY_IPA(pi)`, SROM FEM fields, board flags, and active TX/RX chain mask.
