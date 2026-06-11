# Research: sources/binutils-gdb/sim/bfin/dv-eth_phy.c

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/dv-eth_phy.c`
- Purpose: simple Ethernet PHY register model, conditionally built only when Linux MII headers are available.
- Important symbols: `struct eth_phy` stores `regs[REG_PHY_SIZE]`; read/write handlers special-case `MII_BMCR`, hardcode link capability bits for `MII_BMSR` and `MII_LPA`, and preserve fixed IDs in `MII_PHYSID1/2`.
- Dependencies: `linux/types.h`, `linux/mii.h`, simulator HW APIs, and MII constants/macros like `BMSR_*` and `LPA_*`.
- Integration role: registered as `"eth_phy"` and instantiated as a child of `bfin_emac` in several machine layouts via `machs.c`.
- Risks: if Linux MII headers are missing, `eth_phy_finish()` degrades to a trace-only no-op; access width/alignment is not validated; address-to-register mapping is suspicious because offsets are treated as raw byte deltas into a `bu16` array while MII constants are register numbers, which makes odd offsets and overlap possible.
- Study notes: this is a permissive link-status stub meant to unblock EMAC software, not a complete PHY emulation.
