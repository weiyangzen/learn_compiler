# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/core.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/core.c`
- Purpose: Cypress/Infineon vendor override layer for external authentication, extended event mapping, management TX handling, and cfg80211 op customization.
- Important symbols: `brcmf_cyw_ops` exports vendor hooks; `brcmf_cyw_alloc_fweh_info()` sizes the event table to vendor firmware codes; `brcmf_cyw_activate_events()` uses `event_msgs_ext`; `brcmf_cyw_mgmt_tx()` special-cases auth frames through the `"mgmt_frame"` iovar and completion bits on `vif->mgmt_tx_status`; `brcmf_cyw_external_auth()` returns supplicant auth results via `"auth_status"`.
- Dependencies: depends on fwvid vendor hook architecture, cfg80211 mgmt/external-auth APIs, event handling from `fweh.*`, and vendor-private wire structs in `cyw/fwil_types.h`.
- Integration role: adapts generic brcmfmac event codes to vendor-specific firmware numbering and exposes SAE/external-auth behavior expected by newer supplicants.
- Risks/study notes: the auth TX path assumes completion events will arrive and matches them by `packet_id`; timeout/error handling reports status to cfg80211 but keeps vendor semantics fairly opaque. Event parsing trusts minimum structure sizes but otherwise copies frame payloads directly into constructed mgmt frames.
