# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.h

Source group: `group-002581-e5f65bb419ce`
Grouped report: `Docs/researches/groups/group-002581-e5f65bb419ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.h`
- Purpose: public interface for the Spectrum counter allocator.
- Important symbols:
  - `enum mlxsw_sp_counter_sub_pool_id` declares the two caller-visible pool types: `RIF` and `FLOW`.
  - Prototypes expose allocation/free, pool init/fini, and devlink resource registration.
- Integration role: included by other Spectrum modules that need counter IDs without depending on allocator internals.
- Dependencies: pulls in `core.h` and `spectrum.h` for `mlxsw_core` / `mlxsw_sp` types.
- Risks / study notes:
  - The enum order here must remain consistent with `mlxsw_sp_counter_sub_pools[]` indexing in `spectrum_cnt.c`.
  - Interface is intentionally narrow; occupancy and resource internals stay private.
