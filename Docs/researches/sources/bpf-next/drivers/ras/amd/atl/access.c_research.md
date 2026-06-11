# Research: sources/bpf-next/drivers/ras/amd/atl/access.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/access.c`
- Purpose: encapsulates AMD Data Fabric indirect register access through FICAA/FICAD.
- Important symbols: global `df_indirect_mutex` serializes shared PCI config register pairs; `get_accessible_node()` remaps logical node IDs for heterogeneous DF3.5/DF4.5 systems; `__df_indirect_read()` builds FICAA using instance, function, and register fields and supports `DF_BROADCAST`; exported wrappers are `df_indirect_read_instance()` and `df_indirect_read_broadcast()`.
- Dependencies: uses global `df_cfg`, AMD northbridge helpers (`amd_nb_num()`, `node_to_amd_nb()`), and PCI config space APIs.
- Integration role: low-level hardware access layer used by the rest of ATL to query DF topology/configuration.
- Risks: only read path is visible here; accessible-node rewriting is revision-specific and easy to misread; legacy/current FICAA offset split is controlled globally by CPU-family detection in `core.c`.
- Study notes: understand `reg >>= 2` and the legacy `GENMASK(10,2)` path, because the API takes byte offsets but hardware encodes dword register numbers.
