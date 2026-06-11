# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/fwil_types.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/fwil_types.h`
- Purpose: vendor-specific firmware wire definitions for CYW/Cypress extensions.
- Important symbols: `enum brcmf_event_msgs_ext_command` and `struct brcmf_eventmsgs_ext` define `"event_msgs_ext"` iovar payloads; `struct brcmf_auth_req_status_le` carries external auth request/status state; `struct brcmf_mf_params_le` carries management-frame TX parameters.
- Dependencies: includes the generic `fwil_types.h` and uses wireless constants such as `IEEE80211_MAX_SSID_LEN` and `WLAN_PMKID_LEN`.
- Integration role: shared packing contract between `cyw/core.c` and vendor firmware.
- Risks/study notes: `EVENTMSGS_EXT_STRUCT_SIZE` uses `struct eventmsgs_ext` rather than `struct brcmf_eventmsgs_ext`, which is likely intentional only if another visible type exists elsewhere; from this subset alone it stands out as a naming mismatch to verify.
