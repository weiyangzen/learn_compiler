# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/Makefile

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/Makefile`
- Purpose: builds the WCC vendor plugin module for `brcmfmac`.
- Important symbols/config: `obj-m += brcmfmac-wcc.o`; object list is only `core.o` and `module.o`; include paths pull in parent `brcmfmac` headers and shared include dir.
- Dependencies/integration: this is a separate module layered on top of the main driver via the firmware-vendor registration API.
- Risks: plugin build depends on header layout staying stable across parent directories.
- Study notes: useful signal that vendor-specific logic is modularized rather than hardwired into the main transport/core.
