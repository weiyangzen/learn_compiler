# Chunk Research: chunk_8b1f50945f8b_0005

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 35035-41895

## Scope

This chunk covers a contiguous slice of Realtek rtw89 RTL8852C transmit-power limit data. It starts in the middle of `rtw89_8852c_txpwr_lmt_5g` and then enters the beginning and middle of `rtw89_8852c_txpwr_lmt_6g`.

The chunk contains no functions, branches, loops, macros, or executable statements. Its behavior comes from C static initialization of large `const s8` multidimensional tables that are later read by PHY transmit-power limit code.

## APIs And Data

### `rtw89_8852c_txpwr_lmt_5g`

The first part of the chunk continues this declaration, which begins before the requested range:

```c
static
const s8 rtw89_8852c_txpwr_lmt_5g[RTW89_5G_BW_NUM][RTW89_NTX_NUM]
                                 [RTW89_RS_LMT_NUM][RTW89_BF_NUM]
                                 [RTW89_REGD_NUM][RTW89_5G_CH_NUM]
```

Visible lines populate 5 GHz power limits for selected combinations of:

- bandwidth index: `0` through `3` in this chunk
- transmit chain count index: `0` and `1`
- rate-section limit index: only `2` is visible here, corresponding to `RTW89_RS_MCS`
- beamforming index: `0` and `1`, though not all combinations are present
- regulatory domain: `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`
- 5 GHz channel-table indexes, including indexes `0` through `52` with sparse omissions depending on the bandwidth/rate/beamforming tuple

The chunk begins at `[0][0][2][0][RTW89_UK][15]`, so earlier 5 GHz entries for the same table and even the same tuple are outside this chunk. The 5 GHz table closes at line 36952.

Values are signed 8-bit RF power-limit entries. In this visible section, common values include positive limits such as `54`, `62`, `66`, `70`, and `72`, plus many `127` sentinel-like entries used throughout the table. No semantic constant is named for `127` in the initializer itself, so consumers must interpret it by convention or through surrounding PHY logic.

### `rtw89_8852c_txpwr_lmt_6g`

At line 36955 this chunk starts the declaration of the 6 GHz limit table:

```c
static
const s8 rtw89_8852c_txpwr_lmt_6g[RTW89_6G_BW_NUM][RTW89_NTX_NUM]
                                 [RTW89_RS_LMT_NUM][RTW89_BF_NUM]
                                 [RTW89_REGD_NUM][NUM_OF_RTW89_REG_6GHZ_POWER]
                                 [RTW89_6G_CH_NUM]
```

Visible lines initialize 6 GHz limits for:

- bandwidth index: `0` through `3` appear in this chunk, but the table continues after the line range
- transmit chain count index: `0` and `1`
- rate-section limit indexes: `1` (`RTW89_RS_OFDM`) and `2` (`RTW89_RS_MCS`) are visible
- beamforming index: `0` and `1`, depending on tuple
- regulatory domains: `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`
- 6 GHz regulatory power type index: `0` and `1` are visible, corresponding to VLP and LPI; index `2` (STD) is not visible in this chunk
- 6 GHz channel-table indexes `0` through `119` in visible portions, matching `RTW89_6G_CH_NUM`

The 6 GHz table does not end in this chunk. The requested range stops at `[0][1][2][0][RTW89_THAILAND][0][75]`, and the same tuple continues immediately after line 41895.

## Control Flow

There is no local control flow in this chunk. The data path is:

1. `rtw89_8852c_dflt_parms` later stores pointers to `rtw89_8852c_txpwr_lmt_5g` and `rtw89_8852c_txpwr_lmt_6g` in its `.rule_5ghz.lmt` and `.rule_6ghz.lmt` members.
2. PHY code reads these pointers through `rtwdev->rfe_parms`.
3. `rtw89_phy_read_txpwr_limit()` chooses the band-specific table, maps the runtime channel to a channel-table index, indexes by bandwidth, NTX, rate section, BF flag, regulatory domain, and for 6 GHz the 6 GHz power type.
4. If a selected entry is zero, the reader falls back to the `RTW89_WW` default entry. This means omitted static initializers, which default to zero, are intentionally meaningful.
5. The selected RF limit is converted to MAC format and combined with antenna-gain, SAR, and TPE constraints before being returned.

Firmware-provided RFE data can replace the default table pointers at runtime through firmware tx-power limit loading. This chunk is therefore the built-in default data, not necessarily the only data source used by a running device.

## State And Dependencies

The chunk contributes read-only global state:

- `rtw89_8852c_txpwr_lmt_5g`: static file-local `const s8` 5 GHz limit table
- `rtw89_8852c_txpwr_lmt_6g`: static file-local `const s8` 6 GHz limit table

The array shapes depend on constants and enums from rtw89 core headers:

- `RTW89_5G_BW_NUM`, `RTW89_6G_BW_NUM`
- `RTW89_NTX_NUM`
- `RTW89_RS_LMT_NUM`
- `RTW89_BF_NUM`
- `RTW89_REGD_NUM`
- `RTW89_5G_CH_NUM`, `RTW89_6G_CH_NUM`
- `NUM_OF_RTW89_REG_6GHZ_POWER`
- regulatory enum values such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`

Runtime interpretation depends on:

- `rtw89_channel_to_idx()` and `rtw89_channel_6g_to_idx()` for translating hardware channels to the table's final dimension
- `rtw89_regd_get()` and firmware regulatory state for selecting `regd`
- `rtwdev->regulatory.reg_6ghz_power` for selecting the 6 GHz power-type dimension
- `rtw89_phy_read_txpwr_limit()` for fallback and final limit calculation
- SAR, antenna-gain, TPE, and RF-to-MAC conversion helpers that further constrain or transform the raw table value

## Risks

- The chunk begins and ends inside active table initializers. Reviewing only this chunk cannot prove table completeness for any enclosing tuple.
- Sparse designated initializers intentionally leave many entries as zero. Because the consumer treats zero as "fallback to WW", accidental omission of a non-WW entry changes behavior without compile-time failure.
- `127` appears frequently and likely acts as a special permissive or invalid/unlimited marker by convention, but this chunk does not define that meaning. Misinterpreting `127` as an ordinary dBm-derived limit would be unsafe.
- The indexes are numeric for bandwidth, NTX, rate section, BF, 6 GHz power type, and channel index. Any enum reordering or channel-index mapping change would silently retarget many values.
- Regulatory-domain coverage differs between the 5 GHz and 6 GHz visible sections. For example, the 6 GHz portion uses `RTW89_WW` extensively and omits some 5 GHz domains in visible lines, while the 5 GHz portion includes `RTW89_CN`, `RTW89_MEXICO`, and `RTW89_UKRAINE`.
- The built-in defaults can be overridden by firmware-loaded RFE table data, so static-table research alone may not explain observed runtime power limits on all devices.
- Since values are regulatory transmit-power data, incorrect edits can create compliance or connectivity regressions.

## Unresolved Cross-Chunk References

- The beginning of `rtw89_8852c_txpwr_lmt_5g` is before line 35035 and is needed to understand earlier bandwidth/rate/regulatory entries and the exact context for the first visible `[0][0][2][0]` tuple.
- The end of `rtw89_8852c_txpwr_lmt_6g` is after line 41895 and is needed to know the remaining 6 GHz entries and where the table closes.
- The declaration and contents of `rtw89_8852c_txpwr_lmt_2g` are outside this chunk, but all three band tables are grouped together in `rtw89_8852c_dflt_parms`.
- RU power-limit tables (`rtw89_8852c_txpwr_lmt_ru_*`) are outside this chunk and are used by related OFDMA/RU lookup paths.
- `rtw89_8852c_dflt_parms` is much later in the file and provides the visible API surface by connecting these static arrays to the chip's RFE parameters.
- The exact semantic meaning of power values, units, and sentinel `127` must be confirmed in shared PHY/FW code or vendor table-generation rules outside this chunk.
