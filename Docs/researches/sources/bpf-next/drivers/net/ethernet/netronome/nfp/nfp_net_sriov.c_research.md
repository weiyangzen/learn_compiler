# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.c`
- Purpose: PF-side VF configuration operations exposed through app hooks: set/get VF MAC, VLAN/QoS/proto, min/max rate, spoof-check, trust, and link state. The implementation writes into a firmware-owned VF config table/mailbox and triggers `NFP_NET_CFG_UPDATE_VF`.
- Integration/risk/study notes: depends on `vfcfg_tbl2` layout from `nfp_net_sriov.h`, app/PF state, and a “first vNIC” reconfig signal path. Risks are firmware capability gating, VF-index validation, endianness of packed MAC/VLAN fields, and the mailbox-style update protocol where host memory writes must match firmware expectations exactly.
