# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_cna.h

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs_cna.h`
- Purpose: CNA-specific data definitions for FC/Ethernet port statistics and CEE/LLDP/DCBX configuration/status payloads.
- Key symbols/config: `struct bfa_port_fc_stats`, `struct bfa_port_eth_stats`, `struct bfa_cee_lldp_cfg`, `struct bfa_cee_dcbx_cfg`, `struct bfa_cee_attr`, `struct bfa_cee_stats`; constants for LLDP string sizing and capability bitmaps.
- Dependencies/integration: builds on `bfa_defs.h`; consumed by the CEE module and likely by ioctl/ethtool-style reporting code elsewhere in the driver.
- Risks/study notes: several structs are `__packed`, so DMA/firmware layout compatibility is the priority; callers must perform endian fixes explicitly, as shown in `bfa_cee.c`; the DCBX fields are mostly bitmaps/priority arrays, so study them together with the format helpers.
