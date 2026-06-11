# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/core.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/core.c`
- Purpose: provides WCC-specific firmware-vendor operations for `brcmfmac`.
- Important symbols/config: `brcmf_wcc_set_sae_pwd()` maps SAE password provisioning to `brcmf_set_wsec(..., BRCMF_WSEC_PASSPHRASE)`; `brcmf_wcc_alloc_fweh_info()` allocates event-handler storage sized to `BRCMF_WCC_E_LAST`; exported as `brcmf_wcc_ops`.
- Dependencies/integration: plugs into `struct brcmf_fwvid_ops`; depends on generic crypto/event handling types in `core.h`, `fwvid.h`, and cfg80211 crypto settings.
- Risks: `BRCMF_WCC_E_LAST` hard-codes event table size; if firmware emits larger event codes, allocation assumptions break.
- Study notes: very small shim; the interesting part is the ops contract, not complex local logic.
