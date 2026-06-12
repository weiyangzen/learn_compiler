# Chunk Research: chunk_8fc57ab292f5_0006

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 41896-49282

## Scope

This chunk is data-only content from the Realtek `rtw89` RTL8852C table source. It contains no functions, loops, branches, or direct hardware I/O. The visible data belongs to transmit-power regulatory limit tables used by the PHY power-limit path:

- The tail of `rtw89_8852c_txpwr_lmt_6g`, a 6 GHz non-RU transmit-power limit table declared at lines 36954-36958 and closed in this chunk at line 46231.
- The complete `rtw89_8852c_txpwr_lmt_ru_2g` table, declared at lines 46233-46235 and closed at line 47412.
- The beginning and middle of `rtw89_8852c_txpwr_lmt_ru_5g`, declared at lines 47414-47416 and continuing beyond the requested end line.

The entries are sparse C designated initializers indexed by bandwidth or RU size, number of TX chains, rate section and beamforming state for the non-RU table, regulatory domain, 6 GHz power class where applicable, and channel index.

## APIs And Data Defined

- `rtw89_8852c_txpwr_lmt_6g` has type `const s8 [RTW89_6G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][NUM_OF_RTW89_REG_6GHZ_POWER][RTW89_6G_CH_NUM]`. This chunk starts inside that initializer at `[0][1][2][0][RTW89_FCC][1][77] = -2` and includes the final `};`.
- `rtw89_8852c_txpwr_lmt_ru_2g` has type `const s8 [RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`. The chunk includes its full declaration and initializer.
- `rtw89_8852c_txpwr_lmt_ru_5g` has type `const s8 [RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`. The chunk includes entries through `[2][0][RTW89_UK][35]` at line 49282; the rest of that regulatory/channel group and later entries are outside this range.
- The public wiring is indirect: `rtw89_8852c_dflt_parms` assigns these arrays to `.rule_6ghz.lmt`, `.rule_2ghz.lmt_ru`, and `.rule_5ghz.lmt_ru` later in the same file.
- Index constants come from `core.h`: `RTW89_NTX_NUM` is two TX-chain modes, `RTW89_BF_NUM` is non-BF/BF, `RTW89_RS_LMT_NUM` covers CCK/OFDM/MCS limit sections, `RTW89_RU_NUM` covers RU26/RU52/RU106/RU52_26/RU106_26, `RTW89_2G_CH_NUM` is 14, and `RTW89_5G_CH_NUM` is 53.

## Control Flow

There is no chunk-local runtime control flow. The consuming flow is:

1. RTL8852C chip setup selects `rtw89_8852c_dflt_parms`.
2. Channel changes call the PHY transmit-power limit setup path.
3. `rtw89_phy_read_txpwr_limit()` indexes `.rule_6ghz.lmt` for 6 GHz non-RU limits by band, bandwidth, TX count, rate section, BF state, regulatory domain, 6 GHz power class, and channel index.
4. `rtw89_phy_read_txpwr_limit_ru()` indexes `.rule_2ghz.lmt_ru` or `.rule_5ghz.lmt_ru` by band, RU size, TX count, regulatory domain, and channel index.
5. If a domain-specific table cell is zero, the read helpers fall back to the `RTW89_WW` entry. The resulting limit is converted from RF units to MAC units and then constrained by antenna gain, SAR, and transmit power envelope rules.

The numeric table values therefore affect control flow indirectly by changing the limits selected for subsequent firmware/HW transmit-power programming.

## State And Data Effects

- The arrays are `static const`; this chunk does not mutate driver state.
- Consumers treat values as signed 8-bit RF-domain power limits. Visible values include negative offsets such as `-20`, `-6`, `-4`, and `-2`, ordinary positive limits such as `12`, `34`, `52`, `70`, and `82`, and many `127` placeholders.
- Unspecified designated-initializer cells are zero. In the read helpers, zero has semantic weight because it triggers fallback to `RTW89_WW`, so missing entries are not equivalent to explicit low limits.
- For 6 GHz non-RU limits, this chunk covers regulatory-domain and 6 GHz power-class distinctions for the tail of the table. It includes domains such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`, with some entries also using `RTW89_CN`, `RTW89_MEXICO`, and `RTW89_UKRAINE` in the RU tables.
- For 2 GHz RU limits, this chunk fully defines RU-specific per-regulatory per-channel behavior for channels indexed 0-13. Channel index 13 is commonly set to `127`, while lower channels have domain-specific values.
- For 5 GHz RU limits, the chunk starts at world-wide entries and continues through part of RU index 2, NTX index 0, channel index 35. It does not contain a closing brace for the 5 GHz RU table.

## Dependencies

- `rtw8852c_table.c` includes `phy.h`, `reg.h`, and `rtw8852c_table.h`.
- `rtw8852c_table.h` exposes `rtw89_8852c_dflt_parms`; the individual arrays in this chunk are file-local `static const` data.
- `core.h` defines the table dimensions and enum indexes: channel counts, regulatory-domain IDs, 6 GHz power classes, bandwidth counts, RU size IDs, TX count IDs, rate-section IDs, and BF IDs.
- `phy.c` contains the main consumers: `rtw89_phy_read_txpwr_limit()`, `rtw89_phy_read_txpwr_limit_ru()`, and the fill/set helpers that package limits into firmware command structures.
- Regulatory-domain selection comes from `rtw89_regd_get()` and firmware/country regulatory state. 6 GHz power class selection uses `rtwdev->regulatory.reg_6ghz_power`.
- Additional constraints from SAR, antenna gain, and transmit-power-envelope logic are applied after these table lookups.

## Risks And Invariants

- Table index ordering is the key invariant. Swapping dimensions, regulatory enum names, NTX indexes, BF indexes, or RU indexes would compile but program incorrect power limits.
- The chunk begins and ends inside large initializers. Local validation cannot prove the full 6 GHz table shape before line 41896 or the full 5 GHz RU table shape after line 49282.
- `0` means fallback in the read helpers; it is not simply a harmless default. Adding or removing an explicit nonzero initializer can change regulatory behavior.
- `127` appears frequently as a sentinel-like high/no-limit value in these tables. Because the read path converts and then takes minima with SAR/TPE/antenna-derived limits, changing `127` to a normal value can become an active cap.
- The arrays are regulatory data. Incorrect values may cause over-limit transmission, underpowered operation, country-specific channel failures, or failed compliance testing.
- The 6 GHz table has an extra power-class dimension, while 2 GHz and 5 GHz RU tables do not. Any code generation or manual editing must preserve that difference.
- The requested end line cuts the 5 GHz RU table after `[2][0][RTW89_UK][35]`, leaving the rest of the same channel's domain entries outside this report; cross-chunk merging must not interpret that as an intentionally incomplete channel group.

## Unresolved Cross-Chunk References

- Lines before 41896 contain the declaration and earlier initializer entries of `rtw89_8852c_txpwr_lmt_6g`; they are needed to understand the full 6 GHz non-RU table.
- Lines after 49282 contain the remainder and closing brace of `rtw89_8852c_txpwr_lmt_ru_5g`, plus the later `rtw89_8852c_txpwr_lmt_ru_6g` table.
- The later `rtw89_8852c_dflt_parms` initializer wires these local arrays into the exported RTL8852C RFE parameters; that wiring is outside the requested line range.
- Exact channel-index-to-channel-number mapping comes from `rtw89_channel_to_idx()` and channel lists in `core.h`; this chunk only shows numeric channel indexes.
- The authoritative source for these regulatory values is not visible in the chunk, so the reason for individual country/channel differences and sentinel values must be verified against Realtek regulatory data or generated-table inputs.
