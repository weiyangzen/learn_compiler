# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_resources.c

Source group: `group-002549-4ff0e3bad823`
Grouped report: `Docs/researches/groups/group-002549-4ff0e3bad823_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_resources.c`
Purpose: low-level queue-pair context construction and a small amount of live QP reconfiguration support.

Important symbols/config:
- `mlx4_en_fill_qp_context()` populates `struct mlx4_qp_context` for RX, TX, and RSS QPs: PD/UAR, queue sizes/strides, scheduler queue, user priority, CQ numbers, VLAN-strip behavior, multicast loopback checks, and VXLAN tunnel receive mode.
- `mlx4_en_change_mcast_lb()` toggles multicast loopback checking on an existing QP through `mlx4_update_qp`.
- `mlx4_en_sqp_event()` is a no-op QP event callback.

Dependencies/integration:
- Called from RX/TX/RSS provisioning code, especially `en_rx.c` when creating RSS QPs.
- Reads live netdev feature state (`NETIF_F_LOOPBACK`, `NETIF_F_HW_VLAN_CTAG_RX`) to encode firmware behavior into QP context bits.

Risks:
- This code writes hardware-facing bitfields directly; mistakes here affect packet delivery semantics rather than just software bookkeeping.
- QP context behavior is capability-conditional (`PORT_REMAP`, `LB_SRC_CHK`, VXLAN mode), so behavior varies across firmware generations.
- `mlx4_en_sqp_event()` silently ignores QP events; if firmware starts delivering meaningful async QP faults here, they will be dropped.

Study notes:
- This file is a narrow but important bridge between high-level driver policy and mlx4 QP ABI.
- The VLAN-strip disable bit in `param3` links netdev feature toggles to actual receive descriptor format.
