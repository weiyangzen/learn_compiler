# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw_qos.c

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw_qos.c`
- Purpose: Firmware command wrappers for Enhanced QoS / ETS / per-VPort QoS features.
- Important symbols/configuration: `mlx4_SET_PORT_PRIO2TC`; `mlx4_SET_PORT_SCHEDULER`; `mlx4_ALLOCATE_VPP_get/set`; `mlx4_SET_VPORT_QOS_get/set`; mailbox layout structs `mlx4_set_port_prio2tc_context`, `mlx4_set_port_scheduler_context`, `mlx4_alloc_vpp_param`, `mlx4_set_vport_context`; opcode modifiers `MLX4_ALLOCATE_VPP_*` and `MLX4_SET_VPORT_QOS_*`.
- Dependencies: mlx4 command mailbox API, QoS constants and public API definitions from `fw_qos.h`, generic firmware helpers from `fw.h`.
- Integration role: Encapsulates the specific mailbox formats for traffic-class mapping, scheduler bandwidth/rate limits, VPP allocation per user priority, and granular QoS per VF/VPort.
- Risks: The scheduler uses unit conversion between 100 Mbps and 1 Gbps rate-limit units; callers must pass arrays sized to `MLX4_NUM_TC`/`MLX4_NUM_UP`. The VPort QoS enable bit handling is non-obvious: `set` writes `enable << 31`, while `get` checks low bits of the returned field, so reviewers should verify this matches firmware semantics rather than assuming a symmetric format.
- Study notes: This file is thin but ABI-sensitive. It is best read alongside `fw_qos.h` comments because most policy constraints live in the documented call contracts rather than in code-side validation.
