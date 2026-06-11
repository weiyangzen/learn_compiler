# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c/chunk-f8fa9c59d51a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c/chunk-f8fa9c59d51a-00002-of-00003_research.md` |
| 3 | 524288-634603 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c/chunk-f8fa9c59d51a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f8fa9c59d51a-00001-of-00003`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`

This chunk is a Realtek `rtw88` RTL8814A hardware-configuration table source. It is almost entirely static data: register/value programming sequences for MAC, AGC, baseband, per-rate/baseband power-group tables, and RF radio paths. The file includes `main.h`, `phy.h`, and `rtw8814a_table.h`, so the actual table interpretation and exported table objects come from driver-local PHY/table macros, not from logic visible here.

Important visible symbols:

- `rtw8814a_mac`: MAC register/value pairs, declared through `RTW_DECL_TABLE_PHY_COND(rtw8814a_mac, rtw_phy_cfg_mac)`.
- `rtw8814a_agc`: AGC programming table, dominated by repeated writes to `0x81C` under many condition-marker blocks such as `0x80000001`, `0x90000002`, `0xA0000000`, `0xB0000000`; declared as `rtw_phy_cfg_agc`.
- `rtw8814a_bb`: large baseband initialization table, including common BB registers, mirrored per-RF/path register regions around `0xCxx`, `0xExx`, `0x18xx`, and `0x1Axx`, plus long indirect/table-write style sequences to repeated addresses like `0xC60`, `0xE60`, `0x1860`, `0x1A60`, `0x1998`, and `0x1B80`; declared as `rtw_phy_cfg_bb`.
- `rtw8814a_bb_pg` and variants `rtw8814a_bb_pg_type0`, `type2`, `type3`, `type4`, `type5`, `type7`, `type8`: arrays of `struct rtw_phy_pg_cfg_pair`, each row shaped like `{ band?, path?, rate/group?, reg, mask, value }` from visible field usage. The variants adjust mostly power/value nibbles for the same register sets.
- `rtw8814a_rf_a`: RF radio table for path `A`, declared with `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_a, A)`.
- `rtw8814a_rf_b`: RF radio table for path `B`; this chunk cuts off mid-array, so its declaration and tail are not visible.

The dependency/integration pattern is macro-driven: static `const` arrays are wrapped by `RTW_DECL_TABLE_*` macros, likely producing table descriptors consumed by the RTL8814A PHY setup path. There is no runtime branching code in this chunk; condition-like entries are encoded into the data stream and must be understood by the table parser in included driver code.

Risks and maintenance notes:

- The table format is fragile: a missing pair, reordered conditional marker, or wrong mask/value can silently misprogram hardware.
- The repeated conditional-marker sequences make manual review difficult; changes should be compared against vendor/reference tables or known-good dumps.
- `rtw8814a_bb_pg*` variants are highly duplicated with small value differences, so copy/paste drift is a real risk.
- This chunk is partial: RF path B is truncated, and any later RF paths or final declarations are unavailable here.

Study notes: treat this file as hardware ABI/configuration data, not algorithmic C. The most useful way to study it is to first learn the `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_BB_PG`, `RTW_DECL_TABLE_RF_RADIO`, and `rtw_phy_pg_cfg_pair` definitions, then map the repeated register regions to RTL8814A MAC/BB/RF paths.

### Chunk 2: `chunk-f8fa9c59d51a-00002-of-00003`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`

This chunk is table data for the Realtek `rtw88` RTL8814A driver. It contains the end of the RF path B radio table, full RF radio tables for paths C and D, and large transmit-power-limit configuration tables. There is no executable logic visible here; behavior comes from static data consumed by table-loader macros and driver code outside this chunk.

Important symbols:
- `rtw8814a_rf_c[]`, `rtw8814a_rf_d[]`: `static const u32` RF programming sequences made of register/value pairs plus condition/control words such as `0x800000..`, `0x900000..`, `0xA0000000`, `0xB0000000`, and `0x40000000`.
- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)`, `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_c, C)`, `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_d, D)`: publish RF table descriptors for radio paths.
- `rtw8814a_txpwr_lmt`, `rtw8814a_txpwr_lmt_type0`, `type1`, `type2`, `type3`, `type5`, and the beginning of `type7`: arrays of `struct rtw_txpwr_lmt_cfg_pair`, each entry holding six numeric fields. Field names and exact semantics are not visible in this chunk.
- `RTW_DECL_TABLE_TXPWR_LMT(...)`: publishes each transmit-power-limit table.

The RF data repeatedly programs registers such as `0x018`, `0x034`-`0x03C`, `0x055`-`0x066`, `0x081`-`0x08D`, `0x0DF`, and `0x0EF`. RF C and D are structurally very similar but not identical; for example, some `0x03B`, `0x03C`, and later calibration values differ by path. The control-word blocks appear to select variants, but the condition encoding is defined outside this chunk.

The transmit-power-limit tables encode many combinations over small numeric dimensions and channel numbers. Visible channel sets include 2.4 GHz channels `1`-`14`, 5 GHz channels such as `36`-`165`, and wider-channel centers such as `38`, `42`, `46`, `54`, `58`, `62`, `102`, `106`, `110`, `118`, `122`, `126`, `134`, `151`, `155`, and `159`. Limit values vary by table type; `63` appears frequently and likely has special handling, but its meaning is not defined in the visible source.

Dependencies and integration are table-level: this file depends on `u32`, `struct rtw_txpwr_lmt_cfg_pair`, and the `RTW_DECL_TABLE_*` macros from headers or earlier source not shown. The macros likely create exported/internal descriptors used by RTL8814A initialization, RF calibration, and regulatory transmit-power setup. ABI/binary-tooling relevance is mostly `.rodata` layout and symbol generation: these large const arrays are compiled directly into the driver image, so ordering, counts, and exact literal values matter.

Risks:
- The RF arrays are dense generated-style data; a missing delimiter, swapped register/value word, or wrong conditional marker can silently misprogram hardware.
- Path C/D near-duplicates invite accidental copy/paste drift; some differences are intentional-looking, so mechanical deduplication would be risky without hardware-table provenance.
- The power-limit tables are large and repetitive; validation depends on the consumer’s expected tuple ordering and sentinel handling, neither visible here.
- This chunk starts and ends mid-file, so includes, earlier tables, later continuation of `rtw8814a_txpwr_lmt_type7`, and final registrations are unavailable.

Study notes: treat the RF tables as a small domain-specific bytecode of register writes plus conditions, not as ordinary C logic. For power limits, first locate the definition of `struct rtw_txpwr_lmt_cfg_pair` and the `RTW_DECL_TABLE_TXPWR_LMT` macro before assigning meaning to each numeric field.

### Chunk 3: `chunk-f8fa9c59d51a-00003-of-00003`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`

This chunk is table-heavy hardware configuration for the Realtek `rtw8814a` wireless driver. It contains transmit-power limit tables, thermal/power-tracking compensation tables, and card power-state transition sequences. The file is a data integration point rather than algorithmic code: other driver logic likely consumes these constants to program RF/MAC registers and select calibration curves.

Important visible symbols include `rtw8814a_txpwr_lmt_type8`, plus the tail of `rtw8814a_txpwr_lmt_type7`, each declared through `RTW_DECL_TABLE_TXPWR_LMT(...)`. The power limit entries are `struct rtw_txpwr_lmt_cfg_pair` rows with six numeric fields; the field meanings are not visible here, so the table should be read only through the struct definition elsewhere. Value `63` appears often in the final column and may be a special high/default limit, but that is not defined in this chunk.

The power-tracking section defines many `static const u8` lookup tables sized by `RTW_PWR_TRK_TBL_SZ`, with 5 GHz variants shaped as `[RTW_PWR_TRK_5G_NUM][RTW_PWR_TRK_TBL_SZ]`. Naming encodes band/rate/path categories: `5ga` through `5gd`, `2ga` through `2gd`, and `2g_cck_a` through `2g_cck_d`, with `_n` and `_p` variants. Public aggregate structs expose them as `rtw8814a_rtw_pwrtrk_tbl`, `rtw8814a_rtw_pwrtrk_type0_tbl`, `type2`, `type5`, `type7`, and `type8`, using designated initializers for fields such as `.pwrtrk_5gd_n[RTW_PWR_TRK_5G_1]`.

The power-sequence section defines `struct rtw_pwr_seq_cmd` arrays for hardware state transitions: `init_power_on_8814a`, `trans_carddis_to_cardemu_8814a`, `trans_cardemu_to_act_8814a`, `trans_act_to_cardemu_8814a`, and `trans_cardemu_to_carddis_8814a`. Commands write, poll, or delay against MAC addresses with interface masks such as `RTW_PWR_INTF_USB_MSK`, `RTW_PWR_INTF_PCI_MSK`, and `RTW_PWR_INTF_ALL_MSK`. Each sequence terminates with an `RTW_PWR_CMD_END` row at address `0xFFFF`. Public flow arrays `card_enable_flow_8814a` and `card_disable_flow_8814a` stitch these sequences together and terminate with `NULL`.

Dependencies visible in the chunk are kernel-style types/macros (`u8`, `BIT`) and rtw88-specific ABI/configuration types and constants: `struct rtw_txpwr_lmt_cfg_pair`, `struct rtw_pwr_track_tbl`, `struct rtw_pwr_seq_cmd`, `RTW_PWR_TRK_*`, `RTW_PWR_*`, and `RTW_DECL_TABLE_TXPWR_LMT`. The tables are compile-time constants and are likely referenced by chip ops or chip-info definitions elsewhere.

Risks are mostly data-integrity risks. The tables are large, mostly uncommented, and magic-number driven, so a single wrong literal can silently alter regulatory power limits, thermal compensation, or power sequencing. One visible suspicious value is `111` in `rtw8814a_pwrtrk_type5_2ga_n`, surrounded by values around `10` to `12`; because the array is `u8`, it compiles but looks like a likely typo. There are also non-monotonic spots, such as `rtw8814a_pwrtrk_type5_2g_cck_d_n` dropping from `11` to `10`, which may be intentional calibration data but deserves source validation.

Study notes: read the struct definitions before interpreting the numeric table columns. For power sequencing, focus on the state-machine shape first: enable flow is power-on, card-disabled to emulation, then emulation to active; disable flow reverses active to emulation and then card-disabled. For power tracking, compare table families by type number and band/rate group; many `type0` and `type7` tables are identical in this chunk, while `type5` and `type8` have more varied calibration curves.
