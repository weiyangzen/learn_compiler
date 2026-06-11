# Research: sources/bpf-next/drivers/net/mdio.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio.c`
Purpose: Generic clause 45 MDIO helper library plus MDIO ioctl/ethtool glue for PHY-capable drivers.

Important symbols/config: `mdio45_probe`, `mdio_set_flag`, `mdio45_links_ok`, `mdio45_nway_restart`, `mdio45_ethtool_ksettings_get_npage`, and `mdio_mii_ioctl`. `mdio_if_info` callbacks (`mdio_read`, `mdio_write`) are the abstraction boundary.

Dependencies/integration: Shared by MAC/PHY drivers that already expose MDIO transactions. It converts low-level register state into ethtool link settings and emulates some clause 22 ioctl access atop clause 45 PHYs.

Risks: Several helpers assume working register semantics and may silently degrade on partial/odd PHY implementations. `mdio45_nway_restart()` ignores `mdio_set_flag()` failure and always returns 0 after capability check. Study notes: the ethtool helper is dense; separate it into PMA/PMD media-type decoding, AN advertisement collection, and final speed/duplex resolution.
