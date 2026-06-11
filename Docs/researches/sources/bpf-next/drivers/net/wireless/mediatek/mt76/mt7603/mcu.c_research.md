# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mcu.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/mcu.c`
Purpose: MT7603-specific MCU protocol and firmware download. It frames MCU TXDs, parses sequence-matched responses, downloads firmware based on chip revision, exposes restart/EEPROM sync/channel/tx-power commands, and marks MCU hangs for watchdog recovery.

Important symbols/configuration: `mt7603_mcu_skb_send_msg`, `mt7603_mcu_parse_response`, `mt7603_load_firmware`, `mt7603_mcu_init`, `mt7603_mcu_set_eeprom`, `mt7603_mcu_set_channel`, `mt7603_mcu_set_tx_power`; firmware filenames vary by `is_mt7628()` and silicon revision. Integration role: all runtime channel/power changes and initial firmware boot go through this file.

Risks/study notes: firmware download flow depends on exact register polling/order and a trailer appended to the firmware blob; failures set `mcu_hang` and feed the MAC watchdog path. `mt7603_mcu_set_eeprom` pushes a curated subset of EEPROM bytes rather than the whole blob, so missing fields here would cause silent MCU/PHY misconfiguration.
