# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nic/dcb.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nic/dcb.c`
- Purpose: NIC-app DCBNL implementation backed by a firmware-exposed runtime symbol table and mailbox reconfiguration commands.
- Important symbols/configuration: firmware table offsets for DSCP/PCP/TSA/BW/rate/cap/enable/trust fields; DCB trust/TSA enums translated to firmware values; helpers maintain `struct nfp_dcb` state, rewrite the mapped `dcbcfg_tbl`, and signal updates via `NFP_NET_CFG_MBOX_CMD_DCB_UPDATE`; exported DCBNL ops implement ETS, max-rate, and DSCP app mapping.
- Dependencies/integration: depends on `nfp_rtsym_map`-style mapping via `nfp_pf_map_rtsym()` (not shown), mailbox helpers in `nfp_net`, and public DCB kernel interfaces. It is wired in from NIC app `vnic_init`.
- Risks: userspace-facing setters stage data in both host state and firmware-mapped memory; ordering matters. Trust mode flips automatically based on DSCP entry count. Firmware layout is assumed by hard-coded offsets and requires a matching runtime symbol/table ABI.
- Study notes: this is a concrete consumer of nfpcore facilities: runtime symbol mapping, mailbox control, and persistent app-private state.
