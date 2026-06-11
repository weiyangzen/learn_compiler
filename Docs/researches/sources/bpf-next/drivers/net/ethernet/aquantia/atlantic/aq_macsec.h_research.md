# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_macsec.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_macsec.h`
- Purpose: MACsec configuration/state/statistics types and public entry points.
- Important symbols: `AQ_MACSEC_MAX_SC`, `AQ_MACSEC_MAX_SA`, `enum aq_macsec_sc_sa`, stats structs, `struct aq_macsec_txsc`, `struct aq_macsec_rxsc`, `struct aq_macsec_cfg`, and init/enable/stats APIs.
- Dependencies/integration: only active when `CONFIG_MACSEC` is enabled; consumed by `aq_ethtool.c` and the broader NIC code.
- Study notes: the header makes clear that SW state caches per-SA keys and per-SC busy bitmaps, which explains the replay/reapply logic in `aq_macsec.c`.
