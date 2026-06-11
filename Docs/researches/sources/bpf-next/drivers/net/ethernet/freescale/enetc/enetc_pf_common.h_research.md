# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf_common.h

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf_common.h`
- Purpose: declarations for the PF common helper layer plus a small revision helper.
- Important symbols/configuration: exposes MAC setup, netdev setup, MDIO/phylink lifecycle, RSS key init, VLAN add/remove, and `enetc_get_ip_revision()` which reads `ENETC_G_EIPBRR0`.
- Dependencies/integration: included by both PF implementations.
- Risks/study notes: `enetc_get_ip_revision()` assumes `hw->global` is mapped, so it is PF-only by construction.
