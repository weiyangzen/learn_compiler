# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/defs.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/defs.h`
- Purpose: small shared definitions header for bus types, generic control constants, priorities, band enums, debug bitmasks, and a few driver command IDs.
- Key symbols: `OFF/ON/AUTO`, `PRIO_8021D_*`, `NUMPRIO`, `WL_NUMRATES`, `BRCM_BAND_*`, debug levels `BRCM_DL_*`, `PM_*`, and `PAD` concatenation macro.
- Dependencies/integration: widely included by Broadcom code as a low-level constants header.
- Risks/study notes: this file is light on typing, so many plain integers become implicit protocol/config values elsewhere; command IDs such as `BRCM_SET_CHANNEL` are opaque without the consumer code.
