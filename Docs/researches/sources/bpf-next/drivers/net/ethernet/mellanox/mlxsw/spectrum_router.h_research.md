# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_router.h`
- Purpose: declares the Spectrum router subsystem state (`struct mlxsw_sp_router`) and the public router/SPAN-facing helpers for RIFs, neighbors, nexthops, IP-in-IP, and bridge/LAG replay hooks.
- Important symbols: `mlxsw_sp_router_nve_decap` stores underlay decap match state; `MLXSW_SP_ROUTER_GENALLOC_OFFSET` avoids `gen_pool_alloc()` failure ambiguity; `struct mlxsw_sp_router` aggregates hash tables, LPM trees, delayed works, notifier blocks, decap config, adjacency-group metadata, and a global `lock`.
- Dependencies: tightly coupled to `spectrum.h` and `reg.h`, plus many opaque types declared elsewhere (`mlxsw_sp_rif`, `mlxsw_sp_nexthop`, `mlxsw_sp_ipip_entry`, `net_device`, notifier infrastructure).
- Integration role: this header is the contract consumed by switching/bridging/SPAN code. In this subset, `spectrum_span.c/.h` use `union mlxsw_sp_l3addr` and `mlxsw_sp_l3addr_eq()`, and `spectrum_switchdev.c` calls bridge/LAG replay and bridge VLAN router hooks declared here.
- Risks: the public surface is large and stateful; delayed work, notifier callbacks, atomic counters, and shared lists imply significant lifetime and locking sensitivity. `memcmp()`-based `mlxsw_sp_l3addr_eq()` assumes the full union is initialized consistently.
- Study notes: map the ownership model around `rifs`, neighbor/nexthop hash tables, and delayed works before tracing callers; the declarations suggest router code is a central dependency for both control-plane replay and tunnel offload eligibility.
