# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c/chunk-73c10c4c596b-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c/chunk-73c10c4c596b-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c/chunk-73c10c4c596b-00003-of-00004_research.md` |
| 4 | 786432-937034 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c/chunk-73c10c4c596b-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-73c10c4c596b-00001-of-00004`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`

This chunk is the opening of the Broadcom `brcmsmac` N-PHY implementation. The visible code is mostly register-access helpers, calibration constants, hardware data structures, and large per-channel radio/PHY tuning tables. No executable functions are visible in this chunk.

Purpose: support N-PHY radio setup/calibration for Broadcom wireless hardware by encoding revision-specific thresholds, gain tables, channel frequency mappings, and register programming values.

Important symbols/configuration:
- `READ_RADIO_REG2/3/4`, `WRITE_RADIO_REG2/3/4`, `WRITE_RADIO_SYN`: token-pasting macros that form radio register names based on radio type, register namespace, and core.
- `NPHY_*` constants: noise/ACI thresholds, RSSI calibration targets, PAPD table sizes, temperature limits, RX/TX calibration tone settings, gain limits, and chip-specific control bits.
- `struct nphy_iqcal_params`, `struct nphy_txiqcal_ladder`, `struct nphy_ipa_txcalgains`, `struct nphy_papd_restore_state`, `struct nphy_ipa_txrxgain`: local calibration/gain state carriers.
- `nphy_ipa_rxcal_gaintbl_*`: static IPA RX calibration gain tables split by band and revision.
- `struct chan_info_nphy_2055`, `struct chan_info_nphy_radio205x`, `struct chan_info_nphy_radio2057`, `struct chan_info_nphy_radio2057_rev5`, `struct nphy_sfo_cfg`: table layouts for radio synthesizer, RX/TX tune, and PHY bandwidth values.
- `chan_info_nphy_2055`, `chan_info_nphyrev3_2056`, `chan_info_nphyrev4_2056_A1`, `chan_info_nphyrev5_2056v5`, `chan_info_nphyrev6_2056v6`, `chan_info_nphyrev5n6_2056v7`, `chan_info_nphyrev6_2056v8`, `chan_info_nphyrev6_2056v11`: dense static channel tables for 2.4 GHz and 5 GHz channels. The chunk ends while `chan_info_nphyrev6_2056v11` is still being initialized.
- `NPHY_IPA_REV4_txdigi_filtcoeffs`: digital filter coefficient table; it is typed as `u16` but includes negative constants, so values intentionally wrap into unsigned 16-bit representation.

Dependencies:
- Linux kernel headers: `kernel.h`, `delay.h`, `cordic.h`.
- Broadcom/mac80211 driver internals: `brcm_hw_ids.h`, `aiutils.h`, `chipcommon.h`, `pmu.h`, `d11.h`, `phy_shim.h`, plus local PHY/radio/table headers.
- Register IO helpers such as `read_radio_reg`, `write_radio_reg`, and `read_phy_reg` are used by macros but defined elsewhere.

Integration role:
- This file is part of the `brcmsmac` PHY layer and appears to supply low-level N-PHY radio calibration and channel programming data.
- The table layouts are tightly coupled to radio revisions such as 2055/2056/2057 and PHY revisions. Later code likely selects one table based on detected hardware revision, but that selection logic is not visible here.
- The `PHY_BW*` fields in channel tables likely feed PHY bandwidth/timing register programming for each channel.

Risks:
- The register macros rely on C preprocessor token construction; small naming mismatches in headers will become compile failures or wrong-register access if constants collide.
- The large positional initializers are fragile: struct field order and table column order must remain synchronized.
- Hardware tables contain many magic values with no inline derivation; review requires comparing against vendor data or known-good hardware behavior.
- Signed-looking filter coefficients in `u16` arrays are intentional-looking but easy to misread during refactors.
- Channel tables mix 2.4 GHz and 5 GHz entries and revision variants; incorrect table selection could silently degrade RF behavior.

Study notes:
- Treat this chunk as hardware bring-up data, not ordinary business logic.
- Start by mapping each table struct field to its corresponding initializer column before comparing revisions.
- Pay attention to duplicated core0/core1 fields in `chan_info_nphy_radio205x`; many values are mirrored but not always identical.
- The visible code establishes the constants and data model needed by later calibration/channel-setting functions, which are outside this chunk.

### Chunk 2: `chunk-73c10c4c596b-00002-of-00004`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`

This chunk is almost entirely N-PHY hardware data: per-channel radio programming tables, default radio register tables, transmit power control gain ladders, IQ calibration gain parameters, and PAPD gain correction/scaling tables for Broadcom 2055/2056/2057 radio revisions.

Important visible symbols include channel tables such as `chan_info_nphyrev7_2057_rev4`, `chan_info_nphyrev8_2057_rev5`, `chan_info_nphyrev9_2057_rev5v1`, `chan_info_nphyrev8_2057_rev7`, and `chan_info_nphyrev8_2057_rev8`. These map channel numbers and center frequencies to long sequences of radio/PHY tuning constants. Several tables include both 5 GHz channels and 2.4 GHz channels, with special half-step entries like channels `145`, `147`, etc. at 5725/5735 MHz.

The register initialization tables use `struct radio_regs` or `struct radio_20xx_regs`: `regs_2055`, `regs_SYN_2056*`, `regs_TX_2056*`, `regs_RX_2056*`, and `regs_2057_rev*`. The `0xFFFF` entry is a sentinel, so any consumer likely iterates until that marker. The final fields appear to distinguish normal default values from override/calibration-sensitive entries, but the meaning is only inferable from the struct definitions outside this chunk.

Calibration and power-control data includes `nphy_def_lnagains`, `nphy_lnagain_est0/1`, `tbl_iqcal_gainparams_nphy`, `nphy_tpc_txgain`, `nphy_tpc_loscale`, many `nphy_tpc_txgain_ipa*` variants, PAPD gain deltas, PAD/PGA code lists, and `nphy_papd_scaltbl`. These tables are selected by band, radio revision, internal/external PA path, and calibration mode.

Dependencies visible in this chunk are Linux integer typedefs (`u8`, `u16`, `u32`, `s8`, `s16`, `s32`), struct definitions for channel/register records, and `NPHY_IQCAL_NUMGAINS`. The file depends heavily on exact struct layout: positional initializers make field order ABI-like within the driver source.

Integration role: these tables are firmware-adjacent hardware programming data used by N-PHY channel setup, radio initialization, IQ calibration, transmit power control, and PAPD compensation. They are static in the driver object and not an exported ABI, but binary layout still matters because table consumers likely index fixed fields.

Risks: nearly all values are magic hardware constants with no local validation. Off-by-one selection, missing sentinel entries, wrong radio revision table, or changing `const`/array dimensions can silently misprogram RF hardware. Several tables are duplicated with small per-revision differences, making copy/paste drift likely. Some arrays are mutable `static` rather than `static const`, which increases accidental-write risk unless later code intentionally patches them.

### Chunk 3: `chunk-73c10c4c596b-00003-of-00004`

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

### Chunk 4: `chunk-73c10c4c596b-00004-of-00004`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`

This chunk covers N-PHY calibration and transmit-power control paths for Broadcom `brcmsmac`: RSSI calibration/use, sample-table tone generation, TX IQ/LO calibration, PAPD calibration, RX IQ calibration, RC sweep calibration, and SROM-derived transmit power limit application.

Important visible entry points include `wlc_phy_rssi_cal_nphy`, `wlc_phy_rssi_compute_nphy`, `wlc_phy_tx_tone_nphy`, `wlc_phy_stopplayback_nphy`, `wlc_phy_get_tx_gain_nphy`, `wlc_phy_cal_perical_nphy_run`, `wlc_phy_cal_txiqlo_nphy`, `wlc_phy_cal_rxiq_nphy`, `wlc_phy_txpwr_fixpower_nphy`, `wlc_phy_txpwr_apply_nphy`, `wlc_phy_txpower_recalc_target_nphy`, `wlc_phy_txpwr_papd_cal_nphy`, `wlc_phy_txpwrctrl_enable_nphy`, `wlc_phy_txpwr_index_nphy`, `wlc_phy_txpower_sromlimit_get_nphy`, and `wlc_phy_stay_in_carriersearch_nphy`.

The code is highly revision- and band-dependent. Nearly every path branches on `NREV_GE/IS/LT`, `CHSPEC_IS2G/5G/40`, `PHY_IPA(pi)`, radio revision, SROM fields, and core number. It directly programs PHY tables such as `NPHY_TBL_ID_RFSEQ`, `NPHY_TBL_ID_IQLOCAL`, `NPHY_TBL_ID_SAMPLEPLAY`, `NPHY_TBL_ID_AFECTRL`, `NPHY_TBL_ID_EPSILONTBL*`, `NPHY_TBL_ID_CORE*TXPWRCTL`, and scalar/PAPD tables. It also directly reads and writes many hard-coded PHY register addresses and radio register macros for 2055/2056/2057 radios.

The tone/sample path builds CORDIC IQ samples in `wlc_phy_gen_load_samples_nphy`, writes them with `wlc_phy_loadsampletable_nphy`, and starts playback with `wlc_phy_runsamples_nphy`. Playback may temporarily override BB multiplier and LPF bandwidth controls, with restoration in `wlc_phy_stopplayback_nphy`. These functions are reused by TX IQ/LO calibration, PAPD calibration, RX IQ calibration, and RC sweep.

TX calibration is state-heavy. `wlc_phy_cal_txiqlo_nphy` saves RFSEQ gain state, prepares radio and PHY state through `wlc_phy_txcal_radio_setup_nphy` and `wlc_phy_txcal_physetup_nphy`, loads ladder/start coefficients, runs command sequences, saves best coefficients, stops playback, and restores state. `wlc_phy_cal_perical_nphy_run` orchestrates full or multi-phase calibration, including TX IQ/LO, optional PAPD for IPA, RX IQ, RSSI calibration, idle TSSI, VCO calibration, MAC suspend/resume, and power-control restoration.

PAPD calibration is concentrated in poorly named helpers `wlc_phy_a1_nphy`, `wlc_phy_a2_nphy`, `wlc_phy_a3_nphy`, and `wlc_phy_a4`. These smooth epsilon tables, select gain codes, run calibration modes, compute epsilon offsets, and enable PAPD compensation. The implementation depends on many gain delta tables and radio-revision-specific gain-code arrays visible only by name in this chunk.

RX IQ calibration has separate rev2 and rev3+ implementations. `wlc_phy_rx_iq_est_nphy` triggers IQ estimation hardware and reads accumulators. `wlc_phy_calc_rx_iq_comp_nphy` computes compensation coefficients using accumulated I/Q power and IQ product, retries on low power or divide hazards, and restores old coefficients if calibration fails. Rev3+ RX calibration uses setup/cleanup helpers for radio and PHY loopback paths, optional gain control, optional RC sweep for pre-rev7, and RFSEQ reset. Rev2 has its own loop over cores and gain passes.

Transmit power logic converts SROM power offsets into per-rate limits, maps OFDM/MCS groups, applies CDD/STBC/BW40 offsets, selects gain tables based on PHY/radio/band/IPA/EPA, and can force or restore explicit power indexes. `wlc_phy_txpwrctrl_enable_nphy` switches hardware TPC on/off, writes adjustment tables, toggles PHY control bits, handles older IQ-swap workarounds, and coordinates IPA PAPD state. `wlc_phy_txpwr_index_nphy` snapshots/restores per-core DAC/radio/BB multiplier/IQ/LO calibration state around manual index changes.

Key dependencies visible here are kernel allocation and math helpers (`kmalloc_array`, `kmalloc_objs`, `kfree`, `DIV_ROUND_CLOSEST`, `int_sqrt`, `min/max`, `SPINWAIT`, `WARN`), hardware accessors (`read_phy_reg`, `write_phy_reg`, `mod_phy_reg`, radio register helpers), MAC/shim operations (`wlapi_suspend_mac_and_wait`, `wlapi_enable_mac`, `wlapi_bmac_*`, `bcma_read32`), and driver state in `struct brcms_phy`.

Main risks are state restoration and hardware side effects. Many routines save register/table state in shared arrays and rely on matched cleanup paths. `wlc_phy_cal_txiqlo_nphy` has an early `return -EIO` on TX IQ calibration hardware error inside the command loop, before the later cleanup/restoration block, which is a notable hazard in the visible code. `wlc_phy_stay_in_carriersearch_nphy` uses a nesting counter but does not guard against disable underflow. Several table/register indexes are magic constants, making revision mistakes hard to audit. Calibration paths also allocate with `GFP_ATOMIC` and silently return on allocation failure in sample/PAPD helpers, which can leave callers with partial/no calibration effects.

Study notes: read this as hardware sequencing code, not general DSP code. Track each function by three things: saved state, programmed state, restored state. The central integration flow is `wlc_phy_cal_perical_nphy_run` -> TX IQ/LO calibration -> optional PAPD -> RX IQ calibration -> RSSI/TSSI/power setup. The central power-control flow is SROM limit conversion -> power table setup -> TPC enable/disable -> explicit index override/restore.
