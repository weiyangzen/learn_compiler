# Research: sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_vlan_mcast_filter_mmap.h

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssm/icssm_vlan_mcast_filter_mmap.h`
- Firmware memory-map constants for multicast and VLAN filtering areas in PRU DRAM/SRAM.
- Important symbols: multicast control/mask/table offsets such as `ICSS_EMAC_FW_MULTICAST_FILTER_*`, VLAN filter offsets such as `ICSS_EMAC_FW_VLAN_FLTR_TBL_BASE_ADDR`, and enable-bit definitions for host-accept policy.
- Dependencies: self-contained.
- Integration role: `icssm_prueth.c` and `icssm_switchdev.c` use these offsets to enable/disable multicast filtering, upload hash masks, and update allow/disallow bins.
- Risks/study notes: another firmware ABI header. The driver code shown uses multicast fields heavily but does not use the VLAN filter offsets in this subset, so those are latent/shared definitions.
