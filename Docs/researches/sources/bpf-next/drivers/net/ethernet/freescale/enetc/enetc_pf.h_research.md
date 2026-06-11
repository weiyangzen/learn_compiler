# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf.h

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_pf.h`
- Purpose: shared PF data structures and PF-side interfaces.
- Important symbols/configuration: `struct enetc_pf` holds VF state, MAC filters, message mailboxes, VLAN filter state, MDIO/PCS/phylink objects, capabilities, ops table, and ENETC4 MAFT entry count; `struct enetc_port_caps` captures port resource counts and half-duplex support; `struct enetc_pf_ops` abstracts revision-specific operations such as SI MAC access, PCS lifecycle, and PSFP enablement.
- Dependencies/integration: included by both `enetc_pf.c` and `enetc4_pf.c` plus common helpers; `phylink_to_enetc_pf()` is the bridge used by phylink callbacks.
- Risks/study notes: the struct mixes rev1 and rev4 needs, so some members are only meaningful on one path; `ENETC_MAX_NUM_MAC_FLT` is sized from max VFs and address types, not from runtime hardware capacity.
