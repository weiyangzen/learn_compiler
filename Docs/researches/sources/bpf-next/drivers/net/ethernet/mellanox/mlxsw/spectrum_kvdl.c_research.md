# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_kvdl.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_kvdl.c`
- Purpose: thin synchronization wrapper around hardware KVD linear allocator operations.
- Important symbols: `struct mlxsw_sp_kvdl` stores ops, a mutex, and opaque private state; exported APIs are `mlxsw_sp_kvdl_init/fini/alloc/free/alloc_count_query`.
- Dependencies: device-specific `mlxsw_sp_kvdl_ops` supplied through `mlxsw_sp->kvdl_ops`; Linux mutex and allocation APIs.
- Integration role: central serialized allocator used by subsystems needing hardware indices, such as multicast router eRIF lists, NVE multicast records, IPv6 address pointers, and likely other switch tables.
- Risks: correctness depends almost entirely on backend ops; this layer only serializes access and manages backend private memory. Any backend mismatch between `alloc` and `free` semantics propagates globally.
- Study notes: this file is infrastructure; the useful next step is to trace each `MLXSW_SP_KVDL_ENTRY_TYPE_*` consumer to understand resource pressure.
