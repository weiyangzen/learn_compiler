# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.h`
- Purpose: declares the PHY shim API and collects PHY-facing constants for radar classification, antenna selection/diversity, preamble type, and TX-power table indexing.
- Key symbols: `RADAR_TYPE_*`, `FRA_*` timing constants, `ANTSEL_*`, `ANT_RX_DIV_*`, `WL_TX_POWER_*` index layout, `BRCMS_N_PREAMBLE_*`, plus all `wlapi_*` prototypes.
- Dependencies/integration: includes only `types.h`; this header is meant for PHY-side inclusion, so it doubles as a small shared contract between PHY code and shim implementation.
- Risks/study notes: there is a declared `wlapi_high_update_phy_mode()` with no implementation visible here; many constants are positional indices into power/rate tables, so mismatches with firmware/PHY expectations would be subtle and high impact.
