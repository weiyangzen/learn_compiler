# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf_common.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf_common.c`
- Purpose: common PF/ENETC4 helper layer for MAC programming, netdev feature setup, MDIO/PCS/phylink creation, default RSS key generation, and VLAN hash filtering.
- Important symbols/configuration: `enetc_setup_mac_addresses()` applies DT MAC, bootloader MAC, or random fallback to PF and VFs through revision-specific PF ops; `enetc_pf_netdev_setup()` installs netdev ops, ethtool ops, standard offloads, XDP/PSFP gating, and primary MAC; `enetc_mdiobus_create()` optionally creates external MDIO plus internal PCS MDIO; `enetc_vlan_rx_add_vid()` / `enetc_vlan_rx_del_vid()` maintain a 64-bit hashed VLAN filter bitmap.
- Dependencies/integration: relies on `enetc_pf_ops` from the active PF implementation, MDIO accessors from `enetc_mdio.c`, PCS hooks from either rev1 or rev4 PF, and ethtool ops from driver data; both PF drivers call into it heavily.
- Risks/study notes: supported phylink interfaces are narrower than “all possible” hardware modes in the code shown; VLAN filtering is hash-based, so collisions are inherent; feature enabling is revision-gated, notably advanced/XDP/PSFP paths only for rev1 in this code.
