# Chunk Research: chunk_776e8276b724_0002

Source path: `sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_n.c`
Line range: 4813-13827

## Scope

This chunk is a data-heavy middle section of `phy_n.c`. It starts inside the `chan_info_nphyrev6_2056v11` channel table, continues through N-PHY 2057 channel tables, radio default-register tables for 2055/2056/2057 radios, IQ calibration gain parameters, transmit-power-control gain tables, PAPD gain-delta tables, and ends inside the later `nphy_tpc_txgain_rev3` table. No function bodies are defined in this line range.

## APIs And Data Surfaces

- `chan_info_nphyrev6_2056v11[]` tail: remaining `struct chan_info_nphy_radio205x` rows for radio 2056 rev11 channel/frequency-dependent synthesizer, RX/TX, and PHY bandwidth settings. The table starts before this chunk, so this chunk alone does not show its declaration.
- `chan_info_nphyrev7_2057_rev4[]`, `chan_info_nphyrev8_2057_rev7[]`, and `chan_info_nphyrev8_2057_rev8[]`: `struct chan_info_nphy_radio2057` channel tables for 2057 radio revisions. Entries pair channel/frequency with PLL, logen, TX mixer/PAD/PGA/LNA, and PHY bandwidth values.
- `chan_info_nphyrev8_2057_rev5[]` and `chan_info_nphyrev9_2057_rev5v1[]`: `struct chan_info_nphy_radio2057_rev5` channel tables for radiorev 5 variants. These use a reduced 2 GHz-oriented field layout compared with `struct chan_info_nphy_radio2057`.
- `regs_2055[]`: `struct radio_regs` default radio register values for 2055, with per-band `init_a`/`init_g` and `do_init_a`/`do_init_g` flags.
- `regs_SYN_2056*[]`, `regs_TX_2056*[]`, and `regs_RX_2056*[]`: per-revision `struct radio_regs` defaults for 2056 SYN/TX/RX register spaces. The chunk covers base, A1, rev5, rev6, rev7, rev8, and rev11 variants.
- `regs_2057_rev4[]`, `regs_2057_rev5[]`, `regs_2057_rev5v1[]`, `regs_2057_rev7[]`, and `regs_2057_rev8[]`: `struct radio_20xx_regs` all-band default register lists for 2057 revisions.
- `nphy_def_lnagains[]`, `nphy_lnagain_est0[]`, and `nphy_lnagain_est1[]`: static LNA gain and estimate constants.
- `tbl_iqcal_gainparams_nphy[2][NPHY_IQCAL_NUMGAINS][8]`: IQ calibration lookup rows by band. Rows map a packed gain index to `txgm`, `pga`, `pad`, and four `ncorr` values.
- `nphy_tpc_txgain[]`, `nphy_tpc_loscale[]`, and many `nphy_tpc_txgain_ipa*[]` arrays: transmit power control gain encodings for non-IPA and IPA cases, split by PHY/radio revision and 2 GHz/5 GHz band.
- PAPD-related tables: `nphy_papd_pga_gain_delta_ipa_2g[]`, `nphy_papd_pga_gain_delta_ipa_5g[]`, `nphy_papd_padgain_dlt_2g_2057rev*[]`, `nphy_papd_pgagain_dlt_5g_2057*[]`, `pad_gain_codes_used_2057rev*[]`, `pad_all_gain_codes_2057[]`, `pga_all_gain_codes_2057[]`, and `nphy_papd_scaltbl[]`.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is table-driven from later code:

- `wlc_phy_radio_init_2057()` selects one `regs_2057_rev*` table by `phy_rev`, `radiorev`, and `radiover`, then passes it to `wlc_phy_init_radio_regs_allbands()`.
- `wlc_phy_radio_init_2056()` selects matching `regs_SYN_2056*`, `regs_TX_2056*`, and `regs_RX_2056*` tables, then initializes SYN, TX0, TX1, RX0, and RX1 radio spaces through `wlc_phy_init_radio_regs()`.
- `wlc_phy_chan2freq_nphy()` selects one channel table by PHY/radio revision, linearly searches by channel, returns a matching row pointer, and exposes frequency for range classification.
- `wlc_phy_chanspec_radio2056_setup()` and `wlc_phy_chanspec_radio2057_setup()` consume channel-table row fields and write them into radio registers.
- `wlc_phy_get_ipa_gaintbl_nphy()` selects one `nphy_tpc_txgain_ipa*` table based on band, PHY revision, radio revision, and chip id.
- IQ calibration setup later searches `tbl_iqcal_gainparams_nphy` for a packed gain index and copies row fields into calibration parameters.

## State And Mutability

Most channel tables are `static const`, meaning they should live as immutable calibration data. Many register and gain tables are only `static` without `const`, despite being used as defaults or lookup data. In this chunk, mutable static arrays include `regs_2055`, most 2056 register tables, all 2057 register tables, `nphy_tpc_txgain_ipa*`, PAPD delta/code tables, and `nphy_papd_scaltbl`.

The radio register arrays use an explicit `{0xFFFF, ...}` sentinel consumed by the radio initialization helpers. The channel tables do not use a sentinel; consumers rely on `ARRAY_SIZE()` from the selected compile-time array. TPC and PAPD tables also have no visible sentinel in this chunk; consumers must use fixed expected lengths or implicit index ranges.

## Dependencies

- Struct layouts come from earlier in `phy_n.c`: `struct chan_info_nphy_radio205x`, `struct chan_info_nphy_radio2057`, and `struct chan_info_nphy_radio2057_rev5`.
- `struct radio_regs` and `struct radio_20xx_regs` are declared in `phy_int.h`.
- Register initialization depends on `wlc_phy_init_radio_regs()` and `wlc_phy_init_radio_regs_allbands()` in `phy_cmn.c`, plus low-level `write_radio_reg()` and radio register address macros.
- Table selection depends on PHY/radio revision macros and fields such as `NREV_IS`, `NREV_GE`, `pi->pubpi.phy_rev`, `pi->pubpi.radiorev`, `pi->pubpi.radiover`, `CHSPEC_IS2G`, `CHSPEC_IS5G`, and chip ids such as `BCMA_CHIP_ID_BCM47162`.
- Calibration and power-control consumers depend on constants such as `NPHY_IQCAL_NUMGAINS`, `NPHY_TBL_ID_CORE*TXPWRCTL`, PAPD/TPC register encodings, and board/chip flags outside this chunk.

## Risks

- Several default-register tables are mutable static data. Accidental writes through non-const pointers would globally change later radio initialization behavior.
- The radio init helpers depend on the `0xFFFF` sentinel. A missing or misplaced sentinel in any register table would make initialization walk past the table.
- Channel table consumers linearly search by `chan` and fail if no row matches. Missing channel rows or duplicate rows can cause setup failure or ambiguous calibration.
- `wlc_phy_radio_init_2057()` appears to pass the selected pointer to `wlc_phy_init_radio_regs_allbands()` without a local null check; unsupported revision combinations could become a null dereference unless guarded by callers or unreachable hardware IDs elsewhere.
- The chunk starts and ends inside larger tables, so standalone review cannot validate the full declaration or full length of `chan_info_nphyrev6_2056v11` and `nphy_tpc_txgain_rev3`.
- Encoded `u32` TPC words are opaque in this chunk. Without decode helpers or field masks, it is hard to audit whether entries are monotonic, have legal gain-code fields, or match the hardware revision they target.

## Unresolved Cross-Chunk References

- The beginning of `chan_info_nphyrev6_2056v11[]` is before line 4813; full row count and declaration context require the previous chunk.
- The remainder of `nphy_tpc_txgain_rev3[]` and subsequent non-IPA/EPA gain tables continue after line 13827.
- The primary consumers are after this chunk: radio init around lines 19731-20035, channel table selection/application around lines 20222-20880, TX power table selection around line 17771, and IQ calibration lookup around line 23414.
- Macro definitions, register address constants, and `brcms_phy`/`pubpi` state layout are outside this chunk and are needed to decode every field semantically.
