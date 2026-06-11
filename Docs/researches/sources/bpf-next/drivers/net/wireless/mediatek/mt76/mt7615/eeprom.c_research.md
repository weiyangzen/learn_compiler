# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.c

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.c`
Purpose: EEPROM/OTP/efuse loading and interpretation for MT7615, MT7622, MT7611, and MT7663, including target-power lookup and calibration-data merge logic.

Important symbols/configuration:
- `mt7615_efuse_read()` reads 16-byte OTP blocks through efuse control registers.
- `mt7615_eeprom_init()` orchestrates flash/OTP loading, chip-ID validation, optional OTP fallback, capability parsing, MAC extraction, and override application.
- `mt7615_eeprom_parse_hw_band_cap()` and `mt7615_eeprom_parse_hw_cap()` derive band support and chainmask from EEPROM plus strap pins.
- Power index helpers `mt7615_eeprom_get_target_power_index()` / `mt7615_eeprom_get_power_delta_index()` encode chip/band/channel-group-specific lookup rules.

Dependencies:
- OF helpers for `mediatek,eeprom-merge-otp`.
- EEPROM field offsets/macros from `eeprom.h`.
- Shared mt76 EEPROM helpers and raw register access.

Integration role:
- Provides board-specific identity and RF limits before channel/power setup.
- Supplies calibration data later consumed by MCU channel-switch logic.

Risks:
- OTP merge logic is chip-specific and partially “best effort”; missing calibration bytes can silently skip merge paths.
- `flash_eeprom` naming is subtle: it is set when EEPROM contents validate, not when OTP fallback is used.
- Strap-based NSS detection plus EEPROM TX mask clamping means wrong strap reads affect antenna/chain configuration.

Study notes:
- Read in sequence: raw load -> validation -> capability parse -> calibration merge.
- The target power helpers explain how `init.c` computes channel power tables.
