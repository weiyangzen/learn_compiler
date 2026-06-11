# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/Makefile

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/Makefile`
- Purpose: maps Kconfig symbols to object files for the MT76x0 driver family.
- Important symbols/configuration: `mt76x0-common-y := init.o main.o eeprom.o phy.o`; `mt76x0u-y := usb.o usb_mcu.o`; `mt76x0e-y := pci.o pci_mcu.o`.
- Dependencies: Linux kbuild object aggregation and the Kconfig symbols from the sibling `Kconfig`.
- Integration role: expresses the architectural split between common radio logic and bus-specific bring-up/MCU transport.
- Risks: object membership is the real compilation boundary; adding code to the wrong aggregate changes which transport builds it.
- Study notes: useful as a high-level module map before reading source.
