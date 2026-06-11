# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/main.c

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/main.c`
- Purpose: primary mlx5 RDMA driver implementation and lifecycle orchestration. It wires ib_device ops, port/query behavior, uverbs/ucontext/mmap support, event handling, multiport/LAG/representor integration, and staged device bring-up/teardown.
- Important symbols/configuration: `mlx5_ib_dev_ops` is the main ib_device ops table; `pf_profile`, `raw_eth_profile`, and `plane_profile` define staged init/cleanup sequences (`MLX5_IB_STAGE_*`); module init registers auxiliary drivers for `.rdma`, `.multiport`, and representors. Feature switches come from firmware caps and Kconfig gates such as ODP, eswitch, MACsec, and user access.
- Core integration points: `mlx5_get_vport_access_method()` selects MAD vs HCA-vport vs NIC-vport behavior; `mlx5_ib_query_device()/query_port()/query_pkey()/query_gid()` surface firmware capabilities to RDMA core; `mlx5_ib_add_gid()/del_gid()` program RoCE GIDs and chain into MACsec hooks; `mlx5_ib_alloc_ucontext()` manages DEVX UID, UAR/BFREG accounting, transport domains, and user response ABI.
- Networking/topology logic: includes representor/raw-eth support, RoCE enable/disable, LAG handling, multiport affiliation/unaffiliation, netdev tracking, and speed/link-state propagation via notifiers. `mlx5_ib_get_native_port_mdev()` / `mlx5_ib_put_native_port_mdev()` are key helpers for multiport indirection and refcounting.
- User ABI/binary-tooling relevance: implements mmap command decoding, dynamic/static UAR mapping, VAR/UAR object uverbs, query-context response shaping, and optional caps blocks (`tso_caps`, `rss_caps`, `packet_pacing_caps`, `cqe_comp_caps`, `reg_c0`, etc.). The exact `response_length` growth pattern matters for userspace compatibility.
- Risks: file is concurrency-heavy and cross-cuts workqueues, notifiers, mutexes, spinlocks, xarrays, and staged cleanup. Error unwinds are deep; some helper paths return generic `-ENOMEM` from `__mlx5_ib_add()` even when the real stage error differed. Multiport/LAG state transitions and user mmap/UAR lifetime are especially fragile.
- Study notes: best entry points are `mlx5r_probe()`, `__mlx5_ib_add()`, `mlx5_ib_stage_*`, `mlx5_ib_query_device()`, and `mlx5_ib_alloc_ucontext()`. This file is the control plane; lower-level QP/CQ/MR mechanics live in the other mlx5 IB sources.
