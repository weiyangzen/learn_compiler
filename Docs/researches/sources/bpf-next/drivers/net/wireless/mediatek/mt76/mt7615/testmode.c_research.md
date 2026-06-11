# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/testmode.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/testmode.c`
- Purpose: implements mt76 testmode hooks for TX power, frequency offset, antenna control, RX enable, register backup/restore, and statistics export.
- Important symbols: `tm_change_map[]` maps internal change bits to generic `MT76_TM_ATTR_*`; `mt7615_tm_set_tx_power()` builds a firmware request from EEPROM power data and optional test overrides; `mt7615_tm_set_state()` handles transition side effects.
- Hardware control: `mt7615_tm_reg_backup_restore()` saves/restores MAC/RF antenna-switch registers; `mt7615_tm_set_tx_antenna()` rewrites RF interface and antenna switch registers per chain mask; `mt7615_tm_set_rx_enable()` toggles ARB RX state.
- Dependencies: uses `eeprom.h`, `mcu.h`, many `regs.h` macros, and generic mt76 testmode structures.
- Risks: direct RF/MAC register poking is invasive; backup allocation failure silently disables restore support, and state transitions assume only OFF/IDLE/TX_FRAMES flows visible here.
- Study notes: this file is useful for understanding per-chain power indexing and antenna mux programming, not just user testmode behavior.
