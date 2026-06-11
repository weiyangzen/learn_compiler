# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.h

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/eeprom.h`
Purpose: EEPROM layout definitions and helper utilities for MT7615-family calibration, power, and capability parsing.

Important symbols/configuration:
- Full EEPROM sizing math: base size plus DCOC and TXDPD appended regions (`MT7615_EEPROM_FULL_SIZE`).
- Offset enum `mt7615_eeprom_field` names key locations for MAC address, NIC config, band config, per-chain target power, and chip-specific maxima.
- `enum mt7615_channel_group` and `mt7615_get_channel_group()` classify 5 GHz channels for power table indexing.
- `mt7615_ext_pa_enabled()` infers whether TSSI is disabled for a band from EEPROM bytes.

Dependencies:
- Includes `mt7615.h`; expects nl80211 band enums and kernel bitfield helpers.

Integration role:
- Shared constant source for EEPROM parsing, txpower initialization, and DPD/DCOC application.
- Inline helpers reduce duplicated channel-group logic in `eeprom.c` and MCU power code.

Risks:
- Offsets are magic-number heavy and chip-family dependent; wrong table selection would skew power programming.
- `mt7615_ext_pa_enabled()` reads `MT_EE_NIC_CONF_1 + 1`, which is compact but easy to misread during maintenance.

Study notes:
- Pair this with `eeprom.c`; this file is the schema, `eeprom.c` is the policy.
- The “full size” math matters because calibration blobs are appended after the base EEPROM image.
