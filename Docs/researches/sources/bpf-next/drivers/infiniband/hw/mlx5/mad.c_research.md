# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/mad.c

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/mad.c`
- Purpose: MAD processing and MAD-based device/port querying for InfiniBand and SMI-capable configurations, including PMA counter emulation.
- Important symbols: `mlx5_MAD_IFC()` is the central MAD transport wrapper around `mlx5_cmd_mad_ifc()` with SMI permission checks and MKey/BKey ignore bits; `mlx5_ib_process_mad()` filters supported management classes/methods and routes PMA GETs to `process_pma_cmd()`.
- Counter handling: `process_pma_cmd()` synthesizes PMA class responses using either `mlx5_core_query_vport_counter()` or PPCNT register reads; `pma_cnt_assign()`, `pma_cnt_ext_assign()`, and `pma_cnt_ext_assign_ppcnt()` map firmware counter layouts into IB PMA structures.
- Query helpers: the `mlx5_query_mad_ifc_*` family reads node info, node desc, system image GUID, vendor ID, PKey table, GIDs, and port attributes through MAD IFC. `mlx5_query_ext_port_caps()` prefetches extended port info support into `dev->port_caps`.
- Dependencies/integration: `main.c` selects MAD access for IB devices without `ib_virt`; port/device query paths call these helpers based on `mlx5_get_vport_access_method()`. Relies on `cmd.h` and rdma MAD/SMI/PMA definitions.
- Risks: many fields are extracted via hard-coded offsets into MAD payloads, so ABI/layout mistakes would be severe. PMA logic has multiple fallback paths for native vs multiport vs SMI devices. `out_mad_size`/`out_mad_pkey_index` are accepted by the top-level API but not used in visible code.
- Study notes: read this alongside `main.c`’s vport access-method selector; it explains why some queries go through MAD, HCA vport commands, or NIC vport commands.
