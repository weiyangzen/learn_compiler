# Research: sources/bpf-next/drivers/ras/amd/atl/map.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/map.c`
- Purpose: builds a decoded DRAM address map in `struct addr_ctx` by reading Data Fabric map registers, selecting the active map/offset, deriving interleave topology, and validating that the map is self-consistent before later address translation.
- Important symbols: `get_address_map()` is the public entry; `get_address_map_common()` finds the coherent-station map and normalized offset; `get_global_map_data()` derives `intlv_mode`, interleave bit position, die/socket counts, and total interleave width; `validate_address_map()` rejects illegal combinations.
- Revision handling is central: almost every helper switches on global `df_cfg.rev` and uses different register layouts for `DF2`, `DF3`, `DF3p5`, `DF4`, and `DF4p5`. `df4p5_get_intlv_mode()` also remaps some encoded modes by adding `0x20` to make them unique.
- Dependencies: relies on `internal.h` types/globals, `FIELD_GET`, many bitfield macros from `reg_fields.h`, and hardware accessors such as `df_indirect_read_instance()` / `df_indirect_read_broadcast()`.
- Integration role: this is the core “map discovery” layer for ATL’s software translation path. `system.c` prepares `df_cfg`; later address-conversion code can only work if `ctx->map` here is correct.
- Risks: register-programming assumptions are rigid, so unexpected firmware encodings return `-EINVAL`; `find_normalized_offset()` assumes enabled offsets are strictly increasing; remap arrays are partially filled depending on revision and can contain sentinel `0xFF` values.
- Study notes: pay attention to the differences between `base/limit/ctl/intlv` sources per DF revision and to the split between map selection (`find_normalized_offset`) and topology derivation (`calculate_intlv_bits`).
