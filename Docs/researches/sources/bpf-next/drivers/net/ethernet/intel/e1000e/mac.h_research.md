# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/mac.h

Source group: `group-002481-05a37f00bb06`
Grouped report: `Docs/researches/groups/group-002481-05a37f00bb06_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/mac.h`
- Purpose: public prototypes for shared MAC-layer routines implemented in `mac.c`.
- Important symbols/configuration:
  - Declares generic link/LED/flow-control helpers, address programming helpers, semaphore helpers, PCIe setup, and adaptive IFS routines.
  - Notable exports consumed by `ich8lan.c`: `e1000e_get_bus_info_pcie`, `e1000_set_lan_id_single_port`, `e1000e_init_rx_addrs`, `e1000e_rar_set_generic`, `e1000e_rar_get_count_generic`, `e1000e_config_collision_dist_generic`, `e1000e_disable_pcie_master`, `e1000e_setup_link_generic`.
- Dependencies:
  - Requires `struct e1000_hw` and related enums/macros from `e1000.h`.
- Integration role:
  - Defines the callable surface for MAC-generic services that chipset-specific files install into op tables or call directly.
- Risks:
  - Thin header, but missing/incorrect prototype alignment here would break the driver’s function-pointer-based architecture.
- Study notes:
  - Best read as an index into `mac.c` and as a checklist of generic services used by device-family files.
