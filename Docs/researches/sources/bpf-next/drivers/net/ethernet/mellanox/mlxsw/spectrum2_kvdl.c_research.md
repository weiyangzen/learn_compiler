# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_kvdl.c

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_kvdl.c`
- Purpose: Spectrum-2+ KVD linear allocator driven by hardware resource capacities rather than fixed partitions, with per-entry-type bitmaps and firmware-assisted free/delete.
- Important symbols/configuration:
  - `mlxsw_sp2_kvdl_parts_info[]` maps each `mlxsw_sp_kvdl_entry_type` to a hardware resource type byte plus two resource IDs: one for usage bitmap size and one for represented index range.
  - `struct mlxsw_sp2_kvdl_part` tracks `usage_bit_count`, `indexes_per_usage_bit`, round-robin-ish `last_allocated_bit`, and a bitmap.
  - `mlxsw_sp2_kvdl_part_alloc()` allocates contiguous free usage bits; allocation size is `entry_count * mlxsw_sp_kvdl_entry_size(type)`.
  - `mlxsw_sp2_kvdl_rec_del()` programs `IEDR` on free, so software release is synchronized with firmware KVD linear record deletion.
  - `alloc_size_query()` is trivial: requested count equals allocated count.
- Dependencies: resource access through `core.h`/`resources.h`, register programming via `reg.h`, and type/entry sizing from `spectrum.h`.
- Integration role:
  - Selected by Spectrum-2/3/4 init paths as the common KVDL backend.
  - Consumes hardware-advertised resource capacities populated through `resources.h` parsing and used by common resource registration in `spectrum.c`.
- Risks:
  - Allocation uses a bitmap search with wraparound and contiguous-bit requirement; fragmentation can cause `-ENOBUFS` despite total free capacity.
  - `free()` silently returns if firmware `IEDR` delete fails, leaving software bitmap state unchanged and risking leaks.
  - `indexes_per_usage_bit = index_range / usage_bit_count` assumes exact divisibility and correct resource reporting from hardware.
- Study notes:
  - Unlike Spectrum-1, there is no fixed software partition geometry; resource-defined partition sizes let the same allocator adapt across newer ASICs.
  - The `res_type` field is the ABI-critical bridge from abstract entry types to firmware delete records.
