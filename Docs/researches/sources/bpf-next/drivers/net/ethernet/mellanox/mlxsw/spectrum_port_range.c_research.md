# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_port_range.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_port_range.c`
- Purpose: allocates, deduplicates, configures, and reference-counts ACL L4 port-range registers.
- Important symbols: `mlxsw_sp_port_range_reg_get/put()`, `mlxsw_sp_port_range_reg_configure()`, and `struct mlxsw_sp_port_range_core`.
- Hardware encoding: each configured range consumes one `PPRR` register slot and is later represented by a single bit in the ACL `l4_port_range` key element; both IPv4/IPv6 and TCP/UDP are enabled for the programmed range, with direction controlled by `range.source`.
- Dependencies: xarray allocator, devlink occupancy, `ACL_MAX_L4_PORT_RANGE` resource, and `PPRR` register programming.
- Integration role: auxiliary resource provider for flower port-range matches in `spectrum_flower.c`.
- Risks: lookup is linear over the xarray contents, which is fine only because hardware range count is small; destroy only drops software state, so hardware slot reuse relies on later overwrite rather than explicit clear.
- Study notes: this code is intentionally content-addressed by `(min,max,source)`, so repeated identical range matches share one hardware register.
