# Research: sources/bpf-next/drivers/net/mii.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/mii.c`
- Purpose: generic MII helper library for legacy drivers: ethtool get/set helpers, link/autoneg status helpers, media-change handling, GMII capability detection, and generic MII ioctl handling.
- Important symbols: `mii_ethtool_gset()` and `mii_ethtool_get_link_ksettings()` derive supported/advertised/lp_advertising/speed/duplex from standard MII registers; `mii_ethtool_sset()` and `mii_ethtool_set_link_ksettings()` validate user requests and program BMCR/advertisement registers; `mii_link_ok()` performs the usual double-read of `MII_BMSR`; `mii_check_media()` interprets negotiated media and updates carrier/duplex; `generic_mii_ioctl()` implements `SIOCGMIIPHY`, `SIOCGMIIREG`, `SIOCSMIIREG`.
- Dependencies: `struct mii_if_info` callbacks `mdio_read` / `mdio_write`, standard MII register macros, ethtool legacy and link-ksettings conversion helpers, netdevice carrier APIs.
- Integration role: reusable policy layer for old-style MAC drivers that manage PHY state directly instead of using full PHYLIB phylink-style integration.
- Risks: functionality is clause-22-centric; several APIs are legacy ethtool interfaces; duplex/speed inference assumes conventional MII semantics and does not model modern PHY features beyond 1G GMII support.
- Study notes: compare old `ethtool_cmd` and newer `ethtool_link_ksettings` paths; they are nearly parallel. `generic_mii_ioctl()` also mutates cached `mii_if_info` state, not just hardware.
