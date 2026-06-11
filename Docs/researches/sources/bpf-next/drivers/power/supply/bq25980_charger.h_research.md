# Research: sources/bpf-next/drivers/power/supply/bq25980_charger.h

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/bq25980_charger.h`
- Purpose: register/bitfield ABI header for the `bq25980_charger.c` driver family.
- Important symbols/config: register addresses `BQ25980_BATOVP`..`BQ25980_CHRGR_CTRL_6`; per-variant electrical constants for BUS OCP/OVP and BAT OVP/OCP; masks such as `BQ25980_BATOCP_MASK`, `BQ25980_EN_BYPASS`, `BQ25980_CHG_EN`, `BQ25980_EN_HIZ`, watchdog constants, and ADC scaling constants.
- Dependencies/integration: consumed directly by the C driver for regmap defaults, property conversions, and status decoding; effectively the visible hardware contract for these supported chips.
- Study notes: the file encodes variant differences entirely as macros rather than structs/enums, so correctness depends on selecting the matching `chip_info` entry in the C file.
- Risks: odd-looking constants such as `BQ25980_ENABLE_HIZ = 0xff` are safe only because callers also pass a bitmask to `regmap_update_bits()`; mistakes in min/max pairing would silently alter safety limits.
