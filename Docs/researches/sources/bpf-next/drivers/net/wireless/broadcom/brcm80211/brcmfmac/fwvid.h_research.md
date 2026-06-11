# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.h

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.h`
- Purpose: declares the vendor-ops surface and provides inline wrappers used by the core driver.
- Important symbols: `struct brcmf_fwvid_ops` callback set for feature attach, SAE password handling, event activation/registration, and cfg80211 op customization; wrappers normalize unsupported hooks to `-EOPNOTSUPP` or `-EIO`.
- Dependencies/integration: ties vendor-specific firmware behavior into generic code through `drvr->vops`; includes `firmware.h` and `cfg80211.h` because the callbacks expose those types.
- Risks: `brcmf_fwvid_feat_attach()` dereferences `ifp->drvr->vops` before checking it, unlike the other wrappers; callers therefore need `vops` to be initialized already.
- Study notes: this header shows exactly which behavior varies by firmware vendor in this subset.
