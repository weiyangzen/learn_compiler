# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.h`
- Purpose: minimal header exposing bridge-port lookup and STP-state access to other mlxsw Spectrum code.
- Important symbols: `mlxsw_sp_bridge_port_find()` and `mlxsw_sp_bridge_port_stp_state()`.
- Dependencies: only `linux/netdevice.h` plus opaque bridge structs.
- Integration role: `spectrum_span.c` uses these helpers when resolving mirrored tunnel destinations through bridge forwarding and when checking whether the resolved egress is forwarding.
- Risks: extremely narrow API, but it exposes internal bridge-port objects by pointer, so lifetime assumptions matter.
- Study notes: this header is intentionally tiny; most bridge semantics live privately in `spectrum_switchdev.c`.
