# Research: sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hw.h

Source group: `group-002613-762b1abe13f1`
Grouped report: `Docs/researches/groups/group-002613-762b1abe13f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/netxen/netxen_nic_hw.h`
- Purpose: hardware-facing macro/type header for NetXen NIC register bit manipulation and CRB map metadata.
- Important symbols/configuration:
  - PHY/MAC register bit helpers for GbE/XG paths: `netxen_gb_*`, `netxen_xg_*`, `netxen_get_phy_speed()`, `netxen_get_phy_link()`, `NETXEN_NIU_*` MII register numbers.
  - Promiscuous mode constants: `NETXEN_NIU_NON_PROMISC_MODE`, `NETXEN_NIU_PROMISC_MODE`, `NETXEN_NIU_ALLMULTI_MODE`.
  - CRB translation metadata structs: `crb_128M_2M_sub_block_map_t`, `crb_128M_2M_block_map_t`.
- Dependencies: consumed primarily by `netxen_nic_hw.c`; assumes register constants from `netxen_nic.h`.
- Integration role: provides the inline bitfield vocabulary used to decode link/PHY state and to define the CRB 128M-to-2M mapping table shape.
- Risks:
  - Macros mutate arguments in place; callers must avoid expressions with side effects.
  - Bitfield helpers encode hardware contract directly, so stale definitions would silently misprogram hardware.
- Study notes: this header is mostly a glossary. The two most important parts are the PHY status helpers used by link handling and the CRB map types used to build the large static translation table.
