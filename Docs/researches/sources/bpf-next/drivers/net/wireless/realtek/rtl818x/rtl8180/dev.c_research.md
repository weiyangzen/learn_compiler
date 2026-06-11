# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/dev.c

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/dev.c`
- Purpose: main PCI/mac80211 driver for RTL8180, RTL8185, and RTL8187SE: probe/remove, EEPROM parsing, DMA ring management, IRQ handlers, TX/RX path, MAC/ERP/filter config, software beaconing, and RF backend dispatch.
- Important symbols: `rtl8180_table`, rate/channel tables, queue maps, `rtl8180_handle_rx`, `rtl8180_handle_tx`, `rtl8180_tx`, `rtl8180_init_hw`, ring alloc/free helpers, `rtl8180_ops`, EEPROM access helpers, `rtl8180_probe`.
- Dependencies/integration: depends on PCI DMA, mac80211, `eeprom_93cx6`, memory-mapped CSR layout from `rtl8180.h`/`rtl818x.h`, and RF ops from `rtl8225`, `max2820`, `grf5101`, `sa2400`, `rtl8225se`.
- Risks: extensive per-chip-family branching in one file; many register writes are opaque “black magic”; beaconing is software-scheduled instead of hardware-native; RX/TX DMA ownership ordering relies on memory barriers; `desc_err` in `rtl8187se_interrupt()` is function-static, so it is shared across devices.
- Study notes: trace lifecycle in order: `probe` -> `eeprom_read` -> RF detect -> `start` -> ring init -> `init_hw`; then inspect RX/TX descriptor handling and chip-family-specific interrupt paths.
