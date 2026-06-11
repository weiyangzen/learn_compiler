# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/mesh.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/mesh.c`
- Purpose: mesh-mode support for classic Libertas, including firmware mesh command wrappers, mesh virtual netdev lifecycle, sysfs configuration, and mesh-specific RX/TX steering and ethtool stats.
- Key symbols: `lbs_mesh_access()`, `lbs_mesh_config_send()`, `lbs_mesh_config()`, `lbs_init_mesh()`, `lbs_start_mesh()`, `lbs_add_mesh()`, `lbs_remove_mesh()`, `lbs_mesh_set_dev()`, `lbs_mesh_set_txpd()`, and sysfs attributes like `lbs_mesh`, `anycast_mask`, `bootflag`, `mesh_id`, `protocol_id`.
- Dependencies/integration: consumes mesh-related ABI from `host.h`/`types.h`; hooks into core lifecycle from `main.c`; mesh RX/TX helpers are called from `rx.c` and `tx.c`.
- Risks/study notes: firmware capability/TLV detection is heuristic and version-dependent (`TLV_TYPE_OLD_MESH_ID` vs `TLV_TYPE_MESH_ID`); many sysfs setters rebuild full mesh IE state before sending; persistent config is guarded by `FW_CAPINFO_PERSISTENT_CONFIG`, so behavior differs sharply by firmware.
