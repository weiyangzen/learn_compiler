# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.h

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.h`
- Purpose: public interface for Spectrum IPIP/GRE offload support.
- Important symbols: `enum mlxsw_sp_ipip_type`, `struct mlxsw_sp_ipip_parms`, `struct mlxsw_sp_ipip_entry`, and `struct mlxsw_sp_ipip_ops`.
- Configuration: `mlxsw_sp_ipip_ops` splits tunnel behavior into parameter extraction, nexthop update, offload eligibility, overlay loopback config, decap config, netdev change handling, and remote-address resource management.
- Dependencies: `spectrum_router.h` for L3/RIF types, Linux tunnel headers, and the implementation in `spectrum_ipip.c`.
- Integration role: this is the abstraction layer that lets different Spectrum generations or tunnel types provide distinct behavior behind a common tunnel manager.
- Risks: the header exposes ownership-sensitive callbacks like `rem_ip_addr_set/unset`; callers need strict pairing to avoid KVDL leaks for IPv6-backed tunnels.
- Study notes: the `double_rif_entry` and `inc_parsing_depth` flags are the key per-generation behavioral knobs to track downstream.
