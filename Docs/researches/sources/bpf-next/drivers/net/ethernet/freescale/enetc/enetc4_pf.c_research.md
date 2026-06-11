# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_pf.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_pf.c`
- Purpose: ENETC revision 4 PF driver. It probes the PF PCI function, reads hardware capabilities, initializes NTMP/CBDR-backed table management, configures SIs/rings/MSI-X/VLAN behavior, creates the PF netdev, and implements ENETC4-specific phylink/MAC control.
- Important symbols/configuration: `enetc4_get_port_caps()` populates `struct enetc_port_caps`; `enetc4_default_rings_allocation()` spreads RX/TX BDRs across PF/VFs; `enetc4_pf_set_uc_exact_filter()` and MAFT helpers use NTMP MAFT entries for unicast exact match with hash fallback; `enetc4_pl_mac_link_up/down()` manage port speed, pause, half-duplex flow control, and graceful MAC stop/start; `enetc4_ndev_ops` and `enetc_pl_mac_ops` are the main Linux integration points.
- Dependencies/integration: depends heavily on `enetc_pf_common.*` for MAC, MDIO, phylink, RSS key, VLAN helpers; on `enetc_cbdr.c`/`ntmp.c` via `enetc4_setup_cbdr()`, `ntmp_maft_*`, `ntmp_rsst_*`; on common ENETC core helpers (`enetc_open`, `enetc_configure_si`, `enetc_alloc_msix`, `enetc_get_driver_data`, `enetc_get_si_caps`); exports ENETC4 RSS ops through `enetc4_psi_ops`.
- Risks/study notes: MAFT capacity is explicitly tiny, so multicast always stays hash-based and unicast may fall back to hash under pressure; RX mode changes are deferred to a workqueue and take `rtnl_lock()`, so ordering with remove/shutdown matters; pseudo-MAC and QBU branches change link/MAC programming substantially; ENETC4 uses different register layout/semantics than rev1, so similarly named operations are not interchangeable.
