# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.c`
Purpose: MT7603 EEPROM/OTP loading and calibration merge. It reads base EEPROM via shared `mt76_eeprom_init`, optionally reads efuse blocks into `otp`, merges selected cal-free bytes into EEPROM when DT requests it, validates chip IDs, and derives MAC/antenna capability.

Important symbols/configuration: `mt7603_efuse_read`, `mt7603_efuse_init`, `mt7603_apply_cal_free_data`, `mt7603_eeprom_init`; DT property `mediatek,eeprom-merge-otp` controls merge behavior. Integration role: chip bring-up depends on this before DMA/MCU init so MAC address and antenna mask are known.

Risks/study notes: efuse logic treats all-ones/invalid reads as empty 16-byte blocks and keeps going; merge is selective and skips some bytes on MT7628. Antenna capability is inferred from EEPROM bitfields and `is_mt7688()`, so bad EEPROM contents directly change chainmask and downstream TX-power math.
