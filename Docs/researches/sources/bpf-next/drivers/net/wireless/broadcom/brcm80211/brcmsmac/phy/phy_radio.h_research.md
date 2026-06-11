# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_radio.h

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_radio.h`
- Purpose: register map and bitfield catalog for multiple Broadcom radio blocks used by `brcmsmac` PHY code.
- Important symbols/configuration: common control bits (`RXC0_*`, `TXC0_*`, `TXC1_*`), read offsets (`RADIO_2055_READ_OFF`, `RADIO_2057_READ_OFF`, `RADIO_2064_READ_OFF`), core selectors (`RADIO_MIMO_CORESEL_*`), then very large register-address namespaces for radio revisions/families 2055, 2064, 2056, and 2057 plus mask/shift macros such as `RADIO_2055_RRCAL_START`, `RADIO_2056_VCM_MASK`, and `RADIO_2057_VCM_MASK`.
- Dependencies: none beyond normal preprocessing; this is a pure constant header.
- Integration role: low-level PHY/radio code can use symbolic names instead of raw addresses when programming RF/analog hardware registers, calibration state, gain stages, RSSI routing, PA/TSSI paths, PLL/VCO blocks, and per-core configuration.
- Risks: this file is effectively ABI data. Any wrong constant, duplicated value, or revision mix-up can silently misprogram hardware. The sheer volume of macros also makes manual review and maintenance error-prone.
- Study notes: the visible organization is by radio family/revision, then by functional block. For code reading, first identify the target radio revision, then stay within that macro namespace.
