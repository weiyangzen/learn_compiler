# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_policer.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_policer.c`
- Purpose: policer resource management and hardware programming, currently focused on single-rate global policers.
- Important symbols: `mlxsw_sp_policer_add/del()`, `mlxsw_sp_policer_drops_counter_get()`, family registration, `mlxsw_sp_policer_single_rate_*` helpers, and generation-specific core ops `mlxsw_sp{1,2}_policer_core_ops`.
- Configuration and constraints: single-rate policers occupy the non-CPU slice of the global policer range; only byte-rate policing is accepted; burst must be power-of-two and within per-generation hardware bit limits; rate must fit `QPCR` bounds.
- Dependencies: IDR allocation, devlink resource/occupancy registration, `QPCR` register query/write, and `mlxsw_sp_policer_core_ops` for ASIC-specific burst-size bounds.
- Integration role: shared policer backend consumed by ACL/flower police actions and likely other QoS features requiring global policer indices.
- Risks: family registration loop assumes all entries in `mlxsw_sp_policer_family_arr[]` are valid for indices `0..MAX`; if the enum grows, this table must stay aligned. Resource occupancy and start/end bounds are runtime-derived, so missing core resources break the whole subsystem.
- Study notes: key unit conversions are `bytes/s -> kbps` and `burst bytes -> 512-bit exponent`; those define what userspace rates actually map to in hardware.
