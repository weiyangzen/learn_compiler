# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve_vxlan.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve_vxlan.c`
- Purpose: VXLAN-specific implementation of `mlxsw_sp_nve_ops` for Spectrum-1 and Spectrum-2.
- Important symbols: offload validation `mlxsw_sp_nve_vxlan_can_offload()`, config extraction `mlxsw_sp_nve_vxlan_config()`, generation-specific init/fini/config writers, and exported ops `mlxsw_sp1_nve_vxlan_ops` / `mlxsw_sp2_nve_vxlan_ops`.
- Configuration and constraints: multicast remote IP, unspecified source IP, explicit local interface binding, non-default source-port ranges, TOS not set to inherit, inherited TTL, zero TTL, and nonzero flow label are rejected. IPv4 and IPv6 supported flags differ and are tightly checked.
- Dependencies: Linux VXLAN internals, switch register programming (`TNGCR`, `RTDP`, `TNPC`, `SPVTR`, `SPVID`), parsing-depth management, router decap promotion/demotion, and VXLAN FDB replay/offload-clear helpers.
- Integration role: converts Linux VXLAN netdevice configuration into the single global NVE tunnel configuration consumed by `spectrum_nve.c`.
- Risks: Spectrum-1 and Spectrum-2 initialize underlay attachment differently (`underlay_virtual_router` vs `underlay_rif`); error unwinds must reverse parsing depth, UDP destination-port parsing, config registers, and router state. Spectrum-1 additionally rejects 802.1ad bridges.
- Study notes: the two generation-specific init paths are structurally similar but program different underlay abstractions; compare `mlxsw_sp1_nve_vxlan_config_set()` and `mlxsw_sp2_nve_vxlan_config_set()`.
