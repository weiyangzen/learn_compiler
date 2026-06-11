# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.c

Source group: `group-002785-3d5c8de92064`
Grouped report: `Docs/researches/groups/group-002785-3d5c8de92064_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.c`
- Purpose: cfg80211-facing Wi-Fi Direct implementation: discovery enable/disable, P2P-specific scanning, remain-on-channel/listen, action-frame tx/rx, common-channel search, and dynamic creation/removal of P2P device/GO/client interfaces.
- Important symbols: local wire structs (`brcmf_p2p_disc_st_le`, `brcmf_p2p_scan_le`, P2P action frame layouts), discovery helpers (`brcmf_p2p_enable_discovery`, `brcmf_p2p_escan`), AF workflow (`brcmf_p2p_send_action_frame`, `brcmf_p2p_tx_action_frame`, `brcmf_p2p_af_searching_channel`), and vif lifecycle (`brcmf_p2p_create_p2pdev`, `brcmf_p2p_add_vif`, `brcmf_p2p_del_vif`).
- Dependencies/integration: heavily coupled to `fwil_types.h` structures and firmware iovars (`p2p_disc`, `p2p_state`, `p2p_scan`, `actframe`, `p2p_ifadd`, `p2p_ifupd`, `p2p_ifdel`), while surfacing events upward through cfg80211 management notifications and remain-on-channel callbacks.
- Risks: this is a large firmware-backed state machine using status bits, completions, work items, scan aborts, dwell-time heuristics, and collision handling for GO negotiation. Race-prone areas are action-frame retry/listen sequencing, concurrent vif creation/removal, and the multiple paths that clear or depend on `BRCMF_P2P_STATUS_*` bits.
- Study notes: the clearest reading order is discovery setup -> scan prep -> remain-on-channel -> action-frame send/response flow -> vif creation/removal. The code distinguishes public P2P AF, native P2P AF, and GAS frames because each drives different dwell/search behavior.
