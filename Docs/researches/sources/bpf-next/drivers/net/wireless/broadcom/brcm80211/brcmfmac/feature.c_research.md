# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.c`
- Purpose: runtime feature and quirk detection based on firmware capability strings, iovar probing, WLC version thresholds, known firmware IDs, and chip IDs.
- Important symbols: `brcmf_feat_attach()` is the main detector; `brcmf_fwcap_map`, `brcmf_feat_fwfeat_map`, and `brcmf_feat_wlcfeat_map` encode multiple feature-discovery strategies; `brcmf_feat_debugfs_create()` exports feature state and firmware caps.
- Dependencies: firmware communication through `fwil.*`, chip IDs from `brcm_hw_ids.h`, vendor-specific feature attachment via `brcmf_fwvid_feat_attach()`, and module settings from `common.h`.
- Integration role: produces `drvr->feat_flags` and `drvr->chip_quirks`, which later gate monitor format handling, P2P, WOWL behavior, SAE, scan behavior, and workarounds.
- Risks/study notes: feature probing treats any error other than firmware “unsupported” as feature presence in some helpers, because the condition is `err != -BRCMF_FW_UNSUPPORTED`; that is convenient for firmware quirks but broadens false-positive risk if firmware returns unrelated errors.
