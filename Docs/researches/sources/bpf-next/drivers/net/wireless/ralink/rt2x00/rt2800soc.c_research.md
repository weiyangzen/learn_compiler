# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800soc.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800soc.c`
- Purpose: SoC/platform-device frontend for RT2800 WiSoC hardware using the same MMIO queue/interrupt machinery as PCI but different probe, EEPROM, power, and firmware expectations.
- Important symbols: `rt2800soc_disable_radio`, `rt2800soc_set_device_state`, `rt2800soc_read_eeprom`, stubbed firmware methods that `WARN_ON_ONCE`, `rt2x00soc_probe`, OF match table `ralink,rt2880-wifi`.
- Dependencies: platform bus, OF/device tree, optional clock, MMIO transport, generic RT2800 code, and rt2x00 core probe/remove/suspend/resume helpers.
- Integration role: instantiates `rt2x00_dev` directly from platform resources, sets `RT2X00_CHIP_INTF_SOC`, and then reuses the same shared ops layers as PCI for most runtime behavior.
- Risks: firmware callbacks deliberately warn and return dummy values, so this driver assumes firmware loading is not required on supported SoCs. EEPROM read hardcodes `ioremap(0x1F040000, EEPROM_SIZE)`, making it platform-specific and brittle outside the expected memory map.
- Study notes: compare its `rt2800_ops` table to PCI: register access is identical, but firmware and EEPROM sourcing differ sharply.
