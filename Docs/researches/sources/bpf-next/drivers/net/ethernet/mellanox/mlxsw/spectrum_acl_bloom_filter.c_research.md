# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_bloom_filter.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_bloom_filter.c`
- Purpose: hardware Bloom-filter index calculation and programming for ACL ERP banks, with separate algorithms for Spectrum-2/3 and Spectrum-4.
- Important symbols: `struct mlxsw_sp_acl_bf` stores per-bank refcounts; `mlxsw_sp2_acl_bf_index_get()` and `mlxsw_sp4_acl_bf_index_get()` hash encoded entry keys; `mlxsw_sp_acl_bf_entry_add/del()` update hardware `PEABFE` entries only on first/last reference.
- Dependencies/integration: called by ERP/A-TCAM code when eRP tables are active; depends on `mlxsw_sp->acl_bf_ops` to choose generation-specific hashing; uses encoded A-TCAM keys and region/eRP IDs as Bloom-filter input.
- Risks: deletion ignores `mlxsw_reg_write()` failure, so software state can diverge silently from hardware; `right_shift_array()` relies on chunk-to-chunk contiguous storage and intentionally touches `arr[i + 1]`, which is subtle but documented; hash layout constants are effectively hardware ABI.
- Study notes: the key construction logic matters as much as the CRC tables. For Spectrum-4, the extra right shifts compensate for packing 14 bits of IDs into padding-free chunks.
