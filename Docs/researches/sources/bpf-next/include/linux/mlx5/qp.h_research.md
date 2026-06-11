# Research: sources/bpf-next/include/linux/mlx5/qp.h

Source group: `group-003786-b4fa12b933ec`
Grouped report: `Docs/researches/groups/group-003786-b4fa12b933ec_research.md`

## `sources/bpf-next/include/linux/mlx5/qp.h`
- Purpose: central MLX5 queue-pair/WQE header covering transport states, op parameters, work queue element layout, address vectors, memory registration segments, and core QP objects.
- Important symbols: `enum mlx5_qp_optpar`, `enum mlx5_qp_state`, QP service types (`RC`, `UC`, `UD`, raw Ethernet, UMR, PTP, etc.), WQE sizing constants, control/fence bits, and the many wire-layout structs like `mlx5_wqe_ctrl_seg`, `mlx5_wqe_eth_seg`, `mlx5_av`, `mlx5_wqe_data_seg`, `mlx5_wqe_umr_ctrl_seg`, `mlx5_bsf`, `mlx5_mtt/klm/ksm`.
- Configuration/ABI details: these structs are hardware-facing descriptors with explicit endianness types (`__be32`, `__be64`). `struct_group(trailer, ...)` in `mlx5_wqe_ctrl_seg` preserves grouping/offset semantics. Inline helpers stringify QP types/states and compute default timestamp mode.
- Dependencies: includes MLX5 device/driver headers and indirectly IB types (`struct ib_ah`). Also depends on capability helpers like `mlx5_get_roce_state()`, `MLX5_CAP_ROCE()`, and timestamp-format constants defined elsewhere.
- Integration role: this is the shared contract between MLX5 core, RDMA/Ethernet paths, and firmware-facing send/receive queue construction. `mlx5_core_qp` and `mlx5_core_dct` are the software resource wrappers around these transport objects.
- Risks: this header mixes many unrelated transport and offload modes, so consumers must select only valid segment combinations. Layout or endian mistakes here become device command/data-path bugs. There is at least one user-visible typo-like mapping: `MLX5_QP_ST_UC` stringifies to `"C"`, which is worth verifying in callers/tests.
- Study notes: study it in layers: state/option enums first, then WQE segment formats, then software wrapper structs. Pay attention to which segments are normal data-path descriptors versus mailbox/query object representations.
