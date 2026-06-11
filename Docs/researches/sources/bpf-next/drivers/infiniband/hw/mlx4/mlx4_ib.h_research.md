# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/mlx4_ib.h

Source group: `group-001996-abb0978084c2`
Grouped report: `Docs/researches/groups/group-001996-abb0978084c2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/mlx4_ib.h`
- Purpose: shared private interface for the `mlx4_ib` driver. It defines driver-private object wrappers, SR-IOV/tunnel data structures, feature flags, resource limits, and cross-file function prototypes.
- Important symbols/configuration:
  - Core device/container types: `struct mlx4_ib_dev`, `mlx4_ib_qp`, `mlx4_ib_cq`, `mlx4_ib_mr`, `mlx4_ib_srq`, `mlx4_ib_ah`, `mlx4_ib_ucontext`.
  - SR-IOV/MAD virtualization types: `mlx4_ib_demux_ctx`, `mlx4_ib_demux_pv_ctx`, `mlx4_ib_tunnel_header`, `mlx4_rcv_tunnel_hdr`, `mlx4_ib_sriov`.
  - Flow steering and multicast support: `mlx4_ib_flow`, `mlx4_flow_reg_id`, multicast function prototypes.
  - Config constants: queue buffer counts, QP type extensions, MAD_IFC flags, alias GUID dimensions, page-size mask, steering QPN limits.
  - Inline converters such as `to_mdev()`, `to_mqp()`, `to_mah()` define the object model used throughout the driver.
- Dependencies:
  - Pulls in RDMA verbs/MAD/SA headers and mlx4 device/QP/CQ/doorbell headers.
  - Encodes assumptions about mlx4 capabilities and maximum table sizes (`MLX4_MAX_PORTS`, `MLX4_MFUNC_MAX`, `MLX4_MAX_PORT_GIDS`, `MLX4_MAX_PORT_PKEYS`).
- Integration role: this file is the internal ABI for the driver. Every major `.c` file relies on these layout definitions, especially for SR-IOV tunnel state and resource ownership.
- Risks:
  - Many arrays are dimensioned by firmware/platform constants; off-by-one or port/slave index confusion would be catastrophic.
  - Some ownership conventions are implicit in structure fields (`tx_ring[].ah`, `qp1_proxy`, `guid_cache`, `virt2phys_pkey`) and must match the implementation exactly.
  - Bitflag namespaces mix generic IB flags and mlx4-private flags, especially in `mlx4_ib_qp_flags` and `mlx4_ib_qp_type`.
- Study notes: treat this as the schema for the rest of the files. The quickest payoff is understanding `mlx4_ib_dev`, `mlx4_ib_demux_ctx`, `mlx4_ib_demux_pv_ctx`, and `mlx4_ib_qp`.
