# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.h`
- Purpose: hardware/firmware ABI map for the NFP net control BAR. It defines fixed offsets, feature bits, queue/ring register layouts, stats/mailbox/TLV regions, BPF load parameters, RSS/VXLAN configuration, and capability masks such as `NFP_NET_CFG_CTRL_*`, `NFP_NET_CFG_UPDATE_*`, `NFP_NET_CFG_RSS_*`, `NFP_NET_CFG_TLV_TYPE_*`, plus parsed TLV state in `struct nfp_net_tlv_caps`.
- Integration/risk/study notes: this header is the contract consumed across PF/VF init, ethtool, debug dump, representor, and datapath code; small mistakes in offsets, bit meanings, endian handling, or queue sizing directly corrupt device programming. Study the control-word aliases like `*_ANY`, TLV overwrite semantics for mailbox/stats, and the split between legacy fixed offsets and newer TLV capabilities.
