# Research: sources/bpf-next/fs/dlm/config.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/dlm/config.c`
- Purpose: configfs-backed runtime configuration for DLM clusters, lockspaces, nodes, and communication endpoints, plus exported query helpers for the core DLM code.
- Important symbols/configuration: configfs hierarchy root `clusters_root` (`/config/dlm/...`); object types `dlm_cluster`, `dlm_space`, `dlm_comm`, `dlm_node`; global config `dlm_config`; defaults such as `DEFAULT_TCP_PORT`, `DEFAULT_PROTOCOL`; configfs attrs for cluster/network tuning, per-comm addresses/marks, and per-node weight/recovery flags.
- Dependencies: configfs subsystem, networking address families, DLM comm layers (`midcomms`, `lowcomms`), rhashtable params for RSB names, capability checks (`CAP_SYS_ADMIN`), and internal list/mutex state.
- Integration role: user space populates cluster topology and transport parameters here; DLM core consumes it through `dlm_config_nodes()`, `dlm_comm_seq()`, `dlm_our_nodeid()`, and `dlm_our_addr()`.
- Risks: global pointers `space_list`, `comm_list`, `local_comm` imply singleton-ish assumptions; address writes require binary `sockaddr_storage` payloads, not text; node removal is deferred into `members_gone` until queried; several settings are mutable only when lowcomms is not running.
- Study notes: distinguish configfs object lifecycle (`make_*`, `drop_*`, `release_*`) from query helpers; `dlm_config_nodes()` materializes a snapshot and clears deferred “gone” entries; comm `seq` values are used as change detection tokens.
