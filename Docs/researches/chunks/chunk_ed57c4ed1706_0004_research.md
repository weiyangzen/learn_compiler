# Chunk Research: chunk_ed57c4ed1706_0004

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 26922-35034

## Scope

This chunk is a data-table slice of the Realtek RTW89 8852C PHY/power table source. It begins in the middle of `rtw89_8852c_phy_radiob_regs[]`, ends in the middle of `rtw89_8852c_txpwr_lmt_5g[][][][][][]`, and fully contains several smaller tables between those two oversized initializers.

No executable functions are defined in this range. The chunk defines or partially defines static/const calibration, register-programming, transmit-power, thermal-tracking, TX-shape, and regulatory limit data that later file-level structs expose to the 8852C chip descriptor and common RTW89 PHY code.

## APIs And Data Defined

Visible data objects in this chunk:

- Tail of `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]` from line 26922 through its close at line 29591. The declaration starts at line 16715, outside this chunk. These are RF path-B register/data pairs, later exported through `rtw89_8852c_phy_radiob_table`.
- Full `static const struct rtw89_reg2_def rtw89_8852c_phy_nctl_regs[]` from lines 29593-31368. This is a large NCTL/baseband register script made of `{ addr, data }` pairs, later exported through `rtw89_8852c_phy_nctl_table`.
- Full `static const struct rtw89_txpwr_byrate_cfg rtw89_8852c_txpwr_byrate[]` from lines 31370-31406. Entries encode band, NSS, rate section, starting rate index, byte count, and packed per-rate power values.
- Full thermal tracking delta swing-index arrays from lines 31408-31526: 6 GHz path A/B negative/positive arrays, 5 GHz path A/B negative/positive arrays, 2.4 GHz OFDM path A/B negative/positive arrays, and 2.4 GHz CCK path A/B negative/positive arrays.
- Full `const u8 rtw89_8852c_tx_shape_lmt[RTW89_BAND_NUM][RTW89_RS_TX_SHAPE_NUM][RTW89_REGD_NUM]` from lines 31528-31580. It maps band, rate-section TX-shape class, and regulatory domain to shaping limit selectors.
- Full `const u8 rtw89_8852c_tx_shape_lmt_ru[RTW89_BAND_NUM][RTW89_REGD_NUM]` from lines 31582-31620. It maps band and regulatory domain to RU shaping limit selectors.
- Full `const s8 rtw89_8852c_txpwr_lmt_2g[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]` from lines 31622-33978. This is the 2.4 GHz regulatory power-limit matrix.
- Beginning of `const s8 rtw89_8852c_txpwr_lmt_5g[RTW89_5G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]` from lines 33980-35034. The initializer continues after the chunk.

The driver-facing API is indirect. Near the end of the file, outside this range, `rtw89_8852c_phy_radiob_table`, `rtw89_8852c_phy_nctl_table`, `rtw89_8852c_byr_table`, `rtw89_8852c_trk_cfg`, and `rtw89_8852c_dflt_parms` take pointers to the arrays defined here. `rtw8852c.c` then wires those exported structs into the 8852C chip info.

## Control Flow

There is no C runtime control flow in the requested lines. The control behavior is encoded by table ordering and by consumers outside this chunk:

1. RF path-B initialization iterates `rtw89_8852c_phy_radiob_regs[]` in source order through `rtw89_phy_init_rf_reg()`. For 8852C, the exported table uses `rtw89_phy_config_rf_reg_v1`, so each visible RF register pair is written to RF path B and larger encoded addresses are also stored for firmware RF-reg H2C handling.
2. NCTL initialization iterates `rtw89_8852c_phy_nctl_regs[]` in source order as the chip `nctl_table`. The visible entries include blocks in the `0x8000` range, repeated channel/path-like `0x81xx` and `0x82xx` groups, large `0x95xx`/`0x96xx`/later ranges, and a final trigger/clear sequence at `0x8080`/`0x8088`.
3. By-rate TX power loading uses `rtw89_phy_load_txpwr_byrate()`. For each `rtw89_txpwr_byrate_cfg`, that function walks `len` bytes from `data`, shifts by 8 bits per rate, and writes raw per-rate values into `rtwdev->byr[band]`.
4. Thermal tracking consumers select one of the delta swing-index arrays by band, RF path, and positive/negative thermal direction. RTW89 code expands the 30-entry arrays into larger thermal-offset tables by repeating the last entry once the delta index exceeds `DELTA_SWINGIDX_SIZE`.
5. Power-limit readers index the 2 GHz and 5 GHz matrices by bandwidth, number of TX streams, rate section, beamforming state, regulatory domain, and channel index. The common code applies regulatory selection, SAR/antenna gain handling, and optional dynamic-array overrides outside this table file.

## State And Data Effects

The chunk has no direct side effects. It does not allocate memory, take locks, branch, poll, or perform MMIO/RF writes by itself.

Indirect effects when consumed by the driver:

- `rtw89_8852c_phy_radiob_regs[]` programs RF path B state for the 8852C radio. The visible tail contains many repeated RF page/address patterns, including selector-like high address entries, writes to registers such as `0x033` and `0x03F`, and final writes around `0x0ED`, `0x100EE`, and `0x0FE`.
- `rtw89_8852c_phy_nctl_regs[]` programs NCTL/baseband state and appears to load a large hardware micro-sequence or table into PHY/NCTL address space. Because ordering is preserved by the loader, repeated writes to the same address, such as `0x8080`, are meaningful.
- `rtw89_8852c_txpwr_byrate[]` initializes the device's per-rate base transmit-power offsets for 2 GHz, 5 GHz, and 6 GHz bands. Packed constants such as `0x50505050`, `0x34383c40`, and `0x00000000` become byte-sized power entries.
- Thermal delta arrays affect runtime TX power tracking as temperature changes. Positive and negative arrays are separate, and path A/path B values are not always identical.
- TX shape tables restrict or select spectral shaping behavior by regulatory domain. FCC/IC/Mexico commonly get nonzero shaping selectors in 2 GHz and 5 GHz rows; most 6 GHz rows visible here are zero.
- The 2 GHz and partial 5 GHz power-limit matrices provide signed 8-bit regulatory limits. Many entries are normal small positive values, while `127` appears as a sentinel-like maximum/no-limit value used throughout regulatory tables.

## Dependencies

Visible includes at the top of the file, outside this chunk, are `phy.h`, `reg.h`, and `rtw8852c_table.h`.

Important type and constant dependencies:

- `struct rtw89_reg2_def` is defined in `core.h` as two `u32` fields, `addr` and `data`.
- `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, TX power rule structs, and `struct rtw89_rfe_parms` are defined in `core.h` and provide the pointer contracts used by the exported wrappers.
- `struct rtw89_txpwr_byrate_cfg` and `struct rtw89_txpwr_track_cfg` are defined in `phy.h`.
- Dimension macros and enums include `DELTA_SWINGIDX_SIZE`, `RTW89_BAND_NUM`, `RTW89_RS_TX_SHAPE_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_2G_CH_NUM`, and `RTW89_5G_CH_NUM`.
- Regulatory-domain designators visible in designated initializers include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.
- `rtw89_phy_config_rf_reg_v1`, `rtw89_phy_load_txpwr_byrate`, `rtw89_phy_read_txpwr_limit`, and RFK/thermal tracking code in `rtw8852c_rfk.c` are the main consumers that give these data tables runtime meaning.
- The final exported wrappers and chip-info references are outside the chunk: `rtw89_8852c_phy_radiob_table`, `rtw89_8852c_phy_nctl_table`, `rtw89_8852c_trk_cfg`, `rtw89_8852c_dflt_parms`, and the 8852C chip descriptor in `rtw8852c.c`.

## Risks And Invariants

- Boundary risk: line 26922 starts mid-entry group inside `rtw89_8852c_phy_radiob_regs[]`. The table declaration, earlier RF path-B programming sequence, and immediately preceding entries are outside the chunk.
- Boundary risk: line 35034 stops in the middle of one 5 GHz regulatory-domain/channel group: `[0][0][2][0][RTW89_CN][15] = 127` is visible, but the remaining domains for channel index 15 and the rest of the 5 GHz matrix follow in later lines.
- RF and NCTL register arrays are order-sensitive. Reordering, removing apparent duplicates, or normalizing repeated writes could change hardware programming.
- `struct rtw89_reg2_def` uses raw address/data pairs with no local validation. Wrong addresses or values can silently program incorrect RF/PHY state.
- The by-rate table stores four byte-sized signed-looking values inside a `u32`. Endianness in the source constant is consumed by repeated `data & 0xff` then `data >>= 8`, so the least-significant byte maps to the first rate index.
- Thermal tracking arrays must have exactly `DELTA_SWINGIDX_SIZE` entries for each row. Consumer code indexes up to this size and repeats the last value for larger thermal deltas.
- Multi-dimensional regulatory arrays rely on enum and macro ordering. A change to `RTW89_REGD_NUM`, regulatory enum values, rate-section indexes, bandwidth indexes, or channel-index mapping without regenerating these tables would corrupt lookups.
- `127` appears frequently in TX power limit tables and likely has special "not constrained" semantics in the surrounding regulatory logic. Treating it as a literal low-level dBm value would be unsafe.
- Sparse designated initializers leave unspecified entries as zero. In signed power-limit tables, zero may be a real cap or a default; consumers must distinguish by context rather than assuming omitted entries are invalid.
- These tables encode regulatory behavior. Incorrect values can cause either underpowered operation or regulatory noncompliance.

## Unresolved Cross-Chunk References

- The start and majority of `rtw89_8852c_phy_radiob_regs[]` are before this chunk at line 16715 through line 26921.
- The exported `rtw89_8852c_phy_radiob_table` wrapper is after this chunk near line 57092 and supplies RF path B plus the `rtw89_phy_config_rf_reg_v1` callback.
- The exported `rtw89_8852c_phy_nctl_table` wrapper is after this chunk near line 57099.
- The `rtw89_8852c_byr_table`, `rtw89_8852c_trk_cfg`, and `rtw89_8852c_dflt_parms` structs that expose by-rate, thermal tracking, TX power limit, and TX shape data are after this chunk near lines 57105-57159.
- The rest of `rtw89_8852c_txpwr_lmt_5g` continues after line 35034 and closes later at line 36952.
- 6 GHz TX power limit tables, RU power limit tables, TSSI tables, and final RFE parameter assembly are outside this line range.
- The actual RF/NCTL register semantics require Realtek hardware documentation or generated table provenance; this source slice only exposes raw addresses and values.
