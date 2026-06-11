# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/module.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/module.c`
- Purpose: module init/exit wrapper that registers and unregisters the WCC firmware-vendor ops.
- Important symbols/config: `brcmf_wcc_init()`, `brcmf_wcc_exit()`, `MODULE_IMPORT_NS("BRCMFMAC")`, and registration against `BRCMF_FWVENDOR_WCC`.
- Dependencies/integration: relies on the common firmware-vendor registry in `fwvid.h` and the ops exported from `vops.h`.
- Risks: none beyond module registration lifecycle.
- Study notes: confirms WCC behavior is loaded dynamically, not compiled into a monolith.
