# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.h

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.h`
- Purpose: declares core NVE state and per-encapsulation ops.
- Important symbols: `struct mlxsw_sp_nve_config`, `struct mlxsw_sp_nve`, and `struct mlxsw_sp_nve_ops`.
- Configuration: `mlxsw_sp_nve_config` captures tunnel-global settings such as type, TTL, learning enable, UDP destination port, flowlabel, underlay table/protocol/source IP. `struct mlxsw_sp_nve` tracks shared runtime state, resource caps, and active tunnel count.
- Dependencies: rhashtable support plus the broader Spectrum types from `spectrum.h`.
- Integration role: contract between the NVE core and specific tunnel types like VXLAN.
- Risks: shared `config` in `struct mlxsw_sp_nve` means the design assumes one compatible NVE tunnel configuration across all enabled FIDs.
- Study notes: the header explains why `mlxsw_sp_nve_fid_enable()` performs config conflict checks before allowing another NVE-backed FID.
