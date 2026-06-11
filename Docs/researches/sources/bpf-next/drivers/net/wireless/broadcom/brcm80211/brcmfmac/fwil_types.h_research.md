# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil_types.h

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil_types.h`
- Purpose: wire-format header for firmware iovars/ioctls; it defines the constant space and little-endian structs shared between host driver code and Broadcom firmware.
- Important symbols: scan/association types (`brcmf_scan_params_le`, `_v2`, `brcmf_escan_params_le`, `brcmf_bss_info_le`), P2P control structs (`brcmf_fil_p2p_if_le`, `brcmf_fil_af_params_le`), security material (`brcmf_wsec_key_le`, `brcmf_wsec_pmk_le`, PMKSA v1/v2/v3), wake/PNO/gscan structs, and many firmware bitfields (`BRCMF_WOWL_*`, `BRCMF_STA_*`, `BRCMF_ARP_OL_*`).
- Dependencies/integration: consumed by higher-level transport and cfg80211 code such as `p2p.c` and `fwil.c`; almost every field is `__le*` or fixed-size, so layout stability is part of the ABI.
- Risks/study notes: this file is mostly ABI, so version macros (`BRCMF_BSS_INFO_VERSION`, `BRCMF_SCAN_PARAMS_VERSION_V2`, PMKSA versions, gscan version) matter more than logic; watch for endian conversion, flexible-array sizing, and twin host/firmware struct variants like `brcmf_wsec_key` vs `brcmf_wsec_key_le`.
