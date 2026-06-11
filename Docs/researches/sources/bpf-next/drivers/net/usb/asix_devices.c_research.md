# Research: sources/bpf-next/drivers/net/usb/asix_devices.c

Source group: `group-002706-ccdae04d2a05`
Grouped report: `Docs/researches/groups/group-002706-ccdae04d2a05_research.md`

## `sources/bpf-next/drivers/net/usb/asix_devices.c`
- Purpose: main ASIX device-family implementation for AX88172/772/772A/772B/88178 and related rebrands, including bind/reset/link logic, phylink integration for newer variants, and USB device ID tables.
- Important symbols/configuration: legacy MII-based paths (`ax88172_bind`, `ax88172_link_reset`, `ax88178_reset`, `ax88178_change_mtu`); phylink-based AX88772 path (`ax88772_bind`, `ax88772_init_mdio`, `ax88772_phylink_setup`, `ax88772_init_phy`, suspend/resume/reset helpers); `driver_info` tables and `products[]`.
- Dependencies/integration/risk/study notes: integrates ASIX common helpers, usbnet callbacks, phylib/phylink, runtime PM, and device-specific PHY/GPIO/EEPROM quirks. Risks are variant-specific reset sequences, mixed legacy-MII and phylink codepaths in one file, and PM interactions explicitly called out in comments; study per-family `driver_info` entries to see which lifecycle hooks each product actually uses.
