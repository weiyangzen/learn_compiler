# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mcu.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/mcu.c`
Purpose: MT76x2 family MCU command wrappers for channel switching, CR loading, gain init, and TSSI compensation. Important symbols: `mt76x2_mcu_set_channel`, `mt76x2_mcu_load_cr`, `mt76x2_mcu_init_gain`, `mt76x2_mcu_tssi_comp`. Dependencies/integration: built on generic `mt76_mcu_send_msg`; used by PCI PHY/channel-calibration code and likely USB x2 code elsewhere. Risks/study notes: channel switch is two-phase with a delay between base channel and extension-channel programming, and `mt76x2_mcu_load_cr` packages EEPROM config bits into the message payload.
