# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.h`
- Purpose: flowring data structures and API.
- Important symbols: `struct brcmf_flowring_hash`, `struct brcmf_flowring_ring`, `struct brcmf_flowring_tdls_entry`, and `struct brcmf_flowring`.
- Dependencies: depends on `BRCMF_MAX_IFS` from `core.h` and `enum proto_addr_mode` from protocol-layer headers.
- Integration role: shared contract for bus/protocol code that schedules firmware flowrings.
- Risks/study notes: `BRCMF_FLOWRING_HASHSIZE` is fixed at 512 and must remain a power of two for the masking logic used in `flowring.c`.
