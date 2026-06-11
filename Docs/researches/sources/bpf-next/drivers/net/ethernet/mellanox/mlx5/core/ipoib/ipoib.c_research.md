# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.c`
- Purpose: primary IPoIB RDMA netdevice implementation for mlx5, including profile setup, underlay QP/TIS management, RX/TX resource wiring, open/close paths, multicast attach/detach, and RDMA netdev allocation.
- Important symbols: `mlx5i_nic_profile`, `mlx5i_init/open/close`, underlay QP helpers (`create/init/uninit/destroy`), TIS creation, RX flow-steering setup, and `mlx5_rdma_rn_get_params()` export.
- Dependencies: RDMA verbs, mlx5 flow steering, common mlx5e channel/resource/FS/stat APIs, and multicast group attach/detach command helpers.
- Integration role: bridges RDMA netdev infrastructure with mlx5e datapath primitives. It builds an IPoIB-specific profile that disables unsupported RQ/CQE-compression modes, creates an underlay UD QP, ties RX underlay QPN into flow steering, and uses mlx5e channels for actual packet I/O.
- Risks: open/close ordering is strict: QP state, FS underlay attachment, channels, RX update, activation; failures unwind stepwise. Parent/child sub-interface accounting relies on RTNL and reference discipline. `mlx5i_change_mtu()` performs a safe parameter switch under `state_lock`; child interfaces use different MTU semantics in `ipoib_vlan.c`.
- Study notes: separate “RDMA netdev plumbing” from “mlx5e profile/datastructures”. The underlay QP is the core IPoIB-specific hardware object.
