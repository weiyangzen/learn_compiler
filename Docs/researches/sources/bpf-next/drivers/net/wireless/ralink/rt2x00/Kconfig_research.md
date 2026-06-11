# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/Kconfig

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/Kconfig`
- Purpose: configuration graph for the rt2x00 Ralink driver stack, including common libraries and per-chip drivers.
- Important symbols/configuration: `menuconfig RT2X00`, chip-specific tristates (`RT2400PCI`, `RT2500PCI`, `RT61PCI`, `RT2800*`), library symbols (`RT2X00_LIB_*`, `RT2800_LIB*`), optional debugfs/debug output, and many `select` relationships.
- Dependencies: `MAC80211`, `HAS_DMA`, bus-specific deps (`PCI`, `USB`, `OF`, SoC symbols), firmware loader, LEDs, crypto, EEPROM_93CX6, CRC helpers.
- Integration role: wires chip drivers to shared support libraries and determines which common objects get built.
- Risks: heavy `select` usage can hide transitive feature enablement. Some options are marked experimental. `RT2X00_LIB_LEDS` defaults depend on built-in vs module combinations.
- Study notes: for this subset, `RT2400PCI` and `RT2500PCI` both depend on PCI and pull in `RT2X00_LIB_MMIO`, `RT2X00_LIB_PCI`, and EEPROM support.
