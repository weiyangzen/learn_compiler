# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_ht.h

Source group: `group-002780-2a60f5c2dfd0`
Grouped report: `Docs/researches/groups/group-002780-2a60f5c2dfd0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_phy_ht.h`
- Purpose: small interface header for HT-PHY table access and initialization.
- Important symbols/configuration: `B43_HTTAB_TYPEMASK` plus `B43_HTTAB{8,16,32}` define the packed offset format; exports the read/write helpers, `b43_phy_ht_tables_init()`, and `b43_httab_0x1a_0xc0_late`.
- Dependencies/integration: consumers need `struct b43_wldev` from other headers; this file is the ABI layer between HT-PHY callers and `tables_phy_ht.c`.
- Risks/study notes: minimal abstraction beyond raw macros; late-table size is exposed as a hardcoded constant that must stay synchronized with the backing array.
