# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf.c`
- Purpose: revision 1 PF PCI/netdev driver. It performs PF probe, CBDR initialization, port/RSS/RFS setup, SR-IOV mailbox support, rev1 MAC/VLAN/filter handling, phylink integration, and QoS offload wiring.
- Important symbols/configuration: `enetc_psi_create()` wraps PCI probe plus CBDR/RFS/RSS memory initialization; `enetc_configure_port()` programs rev1 MAC defaults, SI config, RFS sharing, VLAN promisc, and port enable; `enetc_pf_set_rx_mode()` maintains exact/hash MAC filters; `enetc_sriov_configure()` enables mailbox transport and PCI SR-IOV; `enetc_pf_setup_tc()` routes tc setup to MQPRIO/TAPRIO/CBS/ETF/PSFP.
- Dependencies/integration: depends on `enetc_pf_common.*` for MAC address setup, MDIO, phylink, netdev defaults; on `enetc_msg.c` for VF messaging; on `enetc_ierb.*` optionally; on `enetc_qos.c` and MAC Merge helpers for advanced QoS.
- Risks/study notes: rev1-specific behavior includes IERB registration, legacy CBDR control path, and richer tc/XDP support than the ENETC4 PF file shown here; VLAN isolation can be blocked by `ENETC_ERR_VLAN_ISOL`; filter code assumes a small reserved exact-match layout and falls back to hash on failure.
