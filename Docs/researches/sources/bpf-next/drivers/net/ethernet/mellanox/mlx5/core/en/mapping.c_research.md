# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.c`
- Generic refcounted data↔ID mapper built from an `xarray` plus content hash table. `mapping_add` deduplicates identical `data`, allocates a numeric ID with `xa_alloc`, and reference-counts shared mappings; `mapping_find` is RCU read-side lookup by ID.
- Important extras are delayed ID retirement (`MAPPING_GRACE_PERIOD`, pending list, delayed work) to avoid hardware races when an old ID can still arrive after software removes and reuses it, plus shared contexts keyed by external `id/id_len/type` (`mapping_create_for_id`). Risks: callers must respect `data_size` binary equality semantics, delayed cleanup changes reuse timing, and teardown assumes no users after `mapping_destroy`.
