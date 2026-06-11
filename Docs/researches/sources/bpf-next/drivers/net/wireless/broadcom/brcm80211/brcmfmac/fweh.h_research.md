# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.h`
- Purpose: firmware event ABI definitions, public event-handling API, and event packet validation helpers.
- Important symbols: `enum brcmf_fweh_event_code` spans native and abstracted event codes; `struct brcmf_event`, `struct brcmf_event_msg_be`, and `struct brcmf_event_msg` define wire and host formats; `struct brcmf_fweh_info` stores handlers, masks, mapping, and queue state.
- Dependencies: Linux skbuff and Ethernet headers; higher layers use these enums for registration and event interpretation.
- Integration role: formal contract between RX/protocol code, vendor event mapping, and event consumers.
- Risks/study notes: abstract event codes set `BIT(31)` to avoid collisions with firmware-native numbers; any vendor mapping table must preserve that assumption.
