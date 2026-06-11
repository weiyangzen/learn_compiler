# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_pgt.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_pgt.c`
- Purpose: manages PGT/SMID multicast port-group membership indices and per-index member ports.
- Important symbols: MID alloc/free APIs, range alloc/free APIs, `mlxsw_sp_pgt_entry_port_set()`, and internal `mlxsw_sp_pgt_entry` / `mlxsw_sp_pgt_entry_port`.
- Hardware encoding: each logical MID may own an `SMID2` entry whose member bitmap is updated one port at a time; `smpe_index_valid` controls whether SMPE metadata is programmed.
- Dependencies: IDR for MID tracking, `SMID2` register writes, core resource `PGT_SIZE`.
- Integration role: reusable multicast membership table used by higher-level multicast replication logic elsewhere in the driver.
- Risks: membership updates allocate and destroy per-MID objects lazily; repeated single-port writes imply many hardware transactions for large groups. Range allocation uses `idr_alloc_cyclic()` over a chosen base and must fully roll back on partial failure.
- Study notes: distinguish the two layers: MID namespace reservation (`idr` with NULL placeholders) versus actual `pgt_entry` objects created only when a port membership is first installed.
