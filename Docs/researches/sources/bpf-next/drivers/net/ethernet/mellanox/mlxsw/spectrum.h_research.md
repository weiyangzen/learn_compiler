# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum.h

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum.h`
- Purpose: umbrella public header for the Spectrum driver family; defines core driver state, port/VLAN/statistics structures, resource IDs/names, subsystem ops interfaces, and cross-file function contracts.
- Important symbols/configuration:
  - Resource naming and `enum mlxsw_sp_resource_id` extend core devlink resource IDs with Spectrum-specific KVD, span, counters, policers, RIF, and port-range resources.
  - `struct mlxsw_sp` is the top-level device object aggregating ports, resource managers, ops tables, hash tables, parser settings, and generation-specific capabilities like `pgt_smpe_index_valid`.
  - `struct mlxsw_sp_port` captures netdev binding, per-CPU stats, VLAN list, flow blocks, PTP state, DCB/ETS state, buffer headroom, LAG membership, and module mapping.
  - Ops vtables (`mlxsw_sp_ptp_ops`, `mlxsw_sp_kvdl_ops`, `mlxsw_sp_acl_tcam_ops`, `mlxsw_sp_router_ops`, `mlxsw_sp_mall_ops`, etc.) are the main abstraction boundary between common code and generation-specific implementations.
  - Inline helpers cover VXLAN bridge checks, ECN decapsulation handling, lower-device lookup helpers, LAG membership lookup, VLAN lookup, and parser/network namespace access.
- Dependencies: Linux networking headers (`netdevice`, bridge/VLAN, psample, flow offload, VXLAN, ECN), mlxsw core/ACL/register headers, and many forward declarations for sibling subsystems.
- Integration role:
  - Serves as the shared ABI within the driver directory; most `.c` files depend on the structure layouts and vtable contracts declared here.
  - Encodes subsystem ordering assumptions indirectly through which objects live in `struct mlxsw_sp` and what init/fini calls are available.
- Risks:
  - Large shared structs like `mlxsw_sp` and `mlxsw_sp_port` are high-churn coordination points; field ordering and lifetime assumptions matter across many files.
  - Inline helpers assume callers respect external locking/RCU/netdevice invariants; the header does not enforce them.
  - Some APIs expose raw indices/IDs (`fid`, `kvdl`, `policer`, `lag_id`) without typed wrappers, making cross-subsystem misuse possible.
- Study notes:
  - This header is the best map of subsystem boundaries: KVDL, ACL, NVE, FID, policers, PGT, buffers, port-range, switchdev, router, trap.
  - Generation differences are mostly expressed as alternative ops objects exported here and selected in `spectrum.c`.
