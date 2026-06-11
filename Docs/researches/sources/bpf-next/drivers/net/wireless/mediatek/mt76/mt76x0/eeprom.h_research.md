# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.h`
- Purpose: small public interface for MT76x0 EEPROM helpers plus a few local utility inlines.
- Important symbols: `MT76X0U_EE_MAX_VER`, `MT76X0_EEPROM_SIZE`, `s6_to_s8`, `mt76x0_tssi_enabled`, and function prototypes for EEPROM/power helpers.
- Dependencies: shared `mt76x02_eeprom.h` definitions and `mt76x02_dev`.
- Integration role: exposes the EEPROM-derived calibration API to init/PHY code and centralizes tiny data-format helpers.
- Risks: `s6_to_s8` assumes EEPROM power fields are 6-bit signed values; misuse on other encodings would be wrong.
- Study notes: this header is mostly semantic glue; `mt76x0_tssi_enabled` is a key branch point in power-calibration logic.
