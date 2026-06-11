# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/Kconfig

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/Kconfig`
Purpose: configuration surface for Prism54 common and bus-specific front-ends. Important symbols/config: `P54_COMMON` selects `FW_LOADER` and `CRC_CCITT`; `P54_USB`, `P54_PCI`, `P54_SPI`, optional fallback EEPROM (`P54_SPI_DEFAULT_EEPROM`), and internal LED enablement (`P54_LEDS`). Integration role: exposes the split architecture where shared softmac logic lives in `p54common` and transport drivers layer on top. Risks/study notes: firmware and EEPROM requirements are explicit; SPI can ship with a generic EEPROM fallback but PCI/USB cannot.
