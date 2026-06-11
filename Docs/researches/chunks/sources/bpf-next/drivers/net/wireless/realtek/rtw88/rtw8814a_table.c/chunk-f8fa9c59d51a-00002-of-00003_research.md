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
