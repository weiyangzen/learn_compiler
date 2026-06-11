# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_vf.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_vf.c`
- Purpose: revision 1 VF PCI/netdev driver, including VF-side mailbox requests to the PF for primary MAC changes.
- Important symbols/configuration: `enetc_msg_vsi_send()` writes the VF mailbox DMA pointer and waits for PF completion; `enetc_vf_set_mac_addr()` sends `ENETC_MSG_CMD_MNG_MAC`; `enetc_vf_probe()` performs standard PCI probe, allocates a legacy CBDR, SI resources, MSI-X, and the netdev; `enetc_vf_netdev_setup()` installs a narrower feature set than PF.
- Dependencies/integration: pairs with PF mailbox handling from `enetc_msg.c` and `enetc_pf.c`; uses legacy `enetc_setup_cbdr()` and common core helpers for SI configuration, TX/RX, ethtool, and timestamps.
- Risks/study notes: VF revision is hardcoded to `ENETC_REV_1_0` in this file; mailbox DMA for the last message is retained in `si->msg` and freed on remove or on the next send; VF tc support is limited to MQPRIO.
