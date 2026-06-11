# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pub.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pub.h`
- Purpose: central public driver header for shared constants, public state, rate-set structs, BSS description, feature flags, and common core function prototypes.
- Key symbols: PHY type constants (`PHY_TYPE_*`), bandwidth constants, RSSI thresholds, antenna/chain defaults, `struct brcm_rateset`, `struct brcms_c_rateset`, `struct brcms_bss_info`, and `struct brcms_pub` holding driver-wide externally visible state.
- Dependencies/integration: pulls in BCMA, `brcmu_wifi.h`, `types.h`, and `defs.h`; many other brcmsmac units depend on this header for type definitions and exported `brcms_c_*` entry points.
- Risks/study notes: this is a high-fanout contract header, so layout or semantic changes ripple widely; several magic thresholds and defaults are encoded here rather than derived; duplicated antenna-diversity constants also appear in `phy_shim.h`.
