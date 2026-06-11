# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/decl.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/decl.h`
- Purpose: cross-file declarations for the Libertas driver.
- Important symbols: firmware table/callback types, exported function prototypes from TX/RX/main/firmware/ethtool paths.
- Dependencies: netdevice, firmware, nl80211.
- Integration role: shared internal header tying together otherwise separate compilation units.
- Risks: this is a high-fanout declaration surface; mismatches would ripple widely.
