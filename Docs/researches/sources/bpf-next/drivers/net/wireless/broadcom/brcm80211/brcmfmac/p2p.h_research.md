# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.h

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.h`
- Purpose: public state and API definition for the P2P subsystem.
- Important symbols: BSS slot model (`enum p2p_bss_type`, `struct p2p_bss`), status-bit namespace (`enum brcmf_p2p_status`), channel-search helper state (`struct afx_hdl`), and the main runtime container `struct brcmf_p2p_info`.
- Dependencies/integration: used by cfg80211/core code to track P2P device, connection interfaces, action-frame workflow, and remain-on-channel state.
- Risks/study notes: `status` is a raw bitset shared across many async paths in `p2p.c`, so understanding bit meaning is mandatory before following the control flow. This header is the best index for the subsystem’s state machine.
