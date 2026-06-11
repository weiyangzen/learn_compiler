# Research: sources/bpf-next/net/core/of_net.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/of_net.c`
- Purpose: OF/device-tree helpers for PHY mode and MAC-address retrieval.
- Important symbols: `of_get_phy_mode()` parses `"phy-mode"` or `"phy-connection-type"` against `phy_modes()`; `of_get_mac_address_nvmem()` tries device-backed or direct OF nvmem cell `"mac-address"`; `of_get_mac_address()` checks DT properties in precedence order `"mac-address"`, `"local-mac-address"`, `"address"`, then nvmem; `of_get_ethdev_address()` writes the result into `dev->dev_addr`.
- Dependencies/config: OF/property APIs, PHY interface enums, nvmem consumer APIs, and Ethernet address validators.
- Integration role: standardizes board-description driven network device initialization.
- Risks: property `"address"` is historically ambiguous and only accepted if length and validity match; nvmem fallback requires correct platform-device or cell wiring.
- Study notes: precedence and zero-address rejection are the important semantics.
