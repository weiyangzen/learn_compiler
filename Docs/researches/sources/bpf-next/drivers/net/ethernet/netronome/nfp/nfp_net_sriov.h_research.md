# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.h

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.h`
- Purpose: fixed layout for the VF config mailbox/table ABI. It defines capability bits, update bits, per-VF field offsets, control bitfields, VLAN/rate field masks, and public prototypes for VF configuration helpers.
- Integration/risk/study notes: this header is purely ABI-critical. Study how `NFP_NET_VF_CFG_MB_*` and `NFP_NET_VF_CFG_*` fields line up with the read/write patterns in `nfp_net_sriov.c`; any mismatch breaks PF-to-firmware SR-IOV management.
