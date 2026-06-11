# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/core.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/core.c`
- Purpose: vendor-specific `fwvid` operations for Broadcom AP chipsets.
- Important symbols: `brcmf_bca_feat_attach()` clears `BRCMF_FEAT_SAE`; `brcmf_bca_alloc_fweh_info()` allocates event-handler storage sized to `BRCMF_BCA_E_LAST`; exported `brcmf_bca_ops`.
- Dependencies/integration: plugs into the `brcmf_fwvid_ops` interface; called by the vendor registration machinery to customize driver features and firmware event handling.
- Risks: hard-coded event ceiling (`212`) must match firmware expectations; disabling SAE is an explicit policy decision noted as provisional.
- Study notes: this file shows the vendor-overlay mechanism is small and capability-focused, not a separate driver stack.
