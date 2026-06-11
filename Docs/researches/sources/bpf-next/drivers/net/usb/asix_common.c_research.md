# Research: sources/bpf-next/drivers/net/usb/asix_common.c

Source group: `group-002706-ccdae04d2a05`
Grouped report: `Docs/researches/groups/group-002706-ccdae04d2a05_research.md`

## `sources/bpf-next/drivers/net/usb/asix_common.c`
- Purpose: common ASIX support code for vendor command transport, multicast programming, MDIO access, EEPROM/MAC/WOL operations, and generic ASIX multi-packet RX/TX framing helpers.
- Important symbols/configuration: command wrappers `asix_read_cmd`/`asix_write_cmd`; MII mode switching and host-enable polling (`asix_set_sw_mii`, `asix_set_hw_mii`, `asix_check_host_enable`); framing functions `asix_rx_fixup_internal` and `asix_tx_fixup`; shared admin helpers for PHY, RX_CTL, medium status, EEPROM, MAC, and WOL.
- Dependencies/integration/risk/study notes: central utility layer for both `asix_devices.c` and `ax88172a.c`, built on usbnet, phylib MDIO, and ASIX framing rules. Biggest risk is stream reassembly correctness in `asix_rx_fixup_internal` across split URBs and silent desync recovery; study that function carefully if debugging corruption or drop behavior.
