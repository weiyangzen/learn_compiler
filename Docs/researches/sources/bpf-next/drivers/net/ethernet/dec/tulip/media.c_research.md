# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/media.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/media.c`
- Purpose: media/PHY control for Tulip-family chips. It implements MDIO reads/writes, media selection from EEPROM-derived `mediatable`, duplex checking, and PHY discovery.
- Important symbols: `tulip_mdio_read()`, `tulip_mdio_write()`, `tulip_select_media()`, `tulip_check_duplex()`, `tulip_find_mii()`. The file uses chip-specific fast paths for `COMET` and `LC82C168`, plus MDIO bit-banging constants on `CSR9`.
- Dependencies/integration: depends on `struct tulip_private`, `medianame[]`, `tulip_media_cap[]`, `t21142_csr14[]`, MII register constants from `<linux/mii.h>`, and RX/TX restart helpers from `tulip.h`. `tulip_core.c` calls these during probe/open/link maintenance.
- Risks: heavy use of magic register values (`0xA0`, `0xB8`, raw CSR bit patterns), media-leaf parsing is format-sensitive, and link/duplex decisions are spread across chip-specific branches. Locking is split between `mii_lock` and outer device locks, so call context matters.
- Study notes: understand the EEPROM media table types first (`medialeaf.type` 0..6), then follow how `startup` alters behavior. `tulip_find_mii()` is the bridge between generic PHY discovery and later duplex/media transitions.
