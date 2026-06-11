# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/mad.c

Source group: `group-001996-abb0978084c2`
Grouped report: `Docs/researches/groups/group-001996-abb0978084c2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/mad.c`
- Purpose: MAD control plane for `mlx4_ib`. It handles firmware MAD_IFC transactions, IB/RoCE MAD processing, SM/SA snooping, event synthesis, and SR-IOV tunnel demux/mux between wire-facing special QPs and per-slave tunnel QPs.
- Important symbols:
  - `mlx4_MAD_IFC()`: central mailbox-based firmware MAD RPC. It builds 256-byte MAD payload plus optional receive-context extension and calls `mlx4_cmd_box()`.
  - `mlx4_ib_process_mad()`, `ib_process_mad()`, `iboe_process_mad()`: top-level MAD dispatch split by link layer and class.
  - `smp_snoop()`: watches `PORT_INFO`, `PKEY_TABLE`, `GUID_INFO`, `SL_TO_VL_TABLE` SETs and synthesizes `IB_EVENT_*` notifications or cache updates.
  - Tunnel path: `mlx4_ib_send_to_slave()`, `mlx4_ib_send_to_wire()`, `mlx4_ib_demux_mad()`, `mlx4_ib_multiplex_mad()`.
  - Resource lifecycle: `create_pv_resources()`, `destroy_pv_resources()`, `mlx4_ib_init_sriov()`, `mlx4_ib_close_sriov()`.
- Dependencies/configuration:
  - Uses RDMA core MAD/SA/SMI/PMA APIs, mlx4 firmware commands, CQ/QP/PD/AH verbs objects, and SR-IOV capability flags from `dev->caps`.
  - Behavior changes heavily on `mlx4_is_master/slave/mfunc()`, link layer, secure-host mode, and capability bits like `MLX4_DEV_CAP_FLAG_PORT_MNG_CHG_EV`.
  - Wire/tunnel ring sizes are fixed by `MLX4_NUM_TUNNEL_BUFS` and `MLX4_NUM_WIRE_BUFS`.
- Integration role: this is the bridge between RDMA core management traffic and mlx4 firmware/SR-IOV virtualization. `main.c` registers it as `.process_mad`, while `mcg.c` and CM code plug into its class-specific demux/multiplex hooks.
- Risks:
  - Many state machines are lock-sensitive: `sm_lock`, `going_down_lock`, per-QP `tx_lock`, and workqueue ordering must stay consistent during teardown.
  - Tunnel WRID bit packing (`MLX4_TUN_*`) is ABI-like internal protocol; mistakes break completion routing.
  - Mixed IB/RoCE handling is easy to regress because VLAN, MAC, GRH/GID, and P_Key semantics differ by link layer.
  - Cleanup paths are complex; send AH ownership differs between tunnel and wire paths (`rdma_destroy_ah()` vs `kfree()`), so lifetime mismatches are a hazard.
- Study notes: trace one ingress path and one egress path end-to-end. For ingress: CQ completion -> `mlx4_ib_sqp_comp_worker()` -> `mlx4_ib_demux_mad()` -> `mlx4_ib_send_to_slave()`. For egress: tunnel CQ completion -> `mlx4_ib_multiplex_mad()` -> `mlx4_ib_send_to_wire()`.
