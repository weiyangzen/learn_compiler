# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/module.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/module.c`
- Purpose: loadable vendor plugin entry/exit that registers Cypress/Infineon operations with the fwvid subsystem.
- Important symbols: `brcmf_cyw_init()` calls `brcmf_fwvid_register_vendor(BRCMF_FWVENDOR_CYW, ..., &brcmf_cyw_ops)`; exit unregisters it.
- Dependencies: depends on `fwvid.h`, core bus symbols, and `vops.h` for the exported ops table.
- Integration role: enables late-bound vendor behavior without forking the main brcmfmac module.
- Risks/study notes: module import namespace `BRCMFMAC` matches the conditional export pattern in `core.h`; registration order matters if base core probes before plugin load.
