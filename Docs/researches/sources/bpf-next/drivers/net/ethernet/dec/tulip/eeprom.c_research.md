# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/eeprom.c

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/eeprom.c`
- Purpose: EEPROM/SROM parsing support for the shared Tulip driver, including fixups for old/nonstandard boards and a low-level serial EEPROM reader.
- Important symbols/configuration: `eeprom_fixups[]` substitutes media tables for known broken EEPROM layouts; `tulip_build_fake_mediatable()` synthesizes a media table for certain platforms; `tulip_parse_eeprom()` builds `struct mediatable`/`medialeaf` from raw EEPROM data; `tulip_read_eeprom()` bit-bangs CSR9.
- Dependencies/integration: feeds parsed media capabilities into `struct tulip_private` fields such as `mtable`, `sym_advertise`, and flags consumed by Tulip core/media code.
- Risks: parser handles multiple legacy formats and vendor quirks, so pointer arithmetic and bounds checks are critical; multiport-board reuse of `last_mediatable`/`last_ee_data` is stateful and assumes probe ordering.
- Study notes: this file explains where Tulip media knowledge comes from; it is the bridge between raw EEPROM bytes and the higher-level media-switching code in files like `21142.c`.
