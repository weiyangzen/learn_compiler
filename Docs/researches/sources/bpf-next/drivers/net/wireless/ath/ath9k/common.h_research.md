# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/common.h

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/common.h`
Primary shared header for ath9k common code: it aggregates shared subheaders, defines RSSI/filter macros, and declares `struct ath_beacon_config` plus common helper prototypes. The RSSI LPF macros and `IEEE80211_MS_TO_TU` are the main cross-file configuration elements. It integrates shared logic across beacon, init, debug, spectral, and common data-path code. Study note: many timing and RSSI behaviors are macro-based rather than function-based, so call sites implicitly encode policy from this header.
