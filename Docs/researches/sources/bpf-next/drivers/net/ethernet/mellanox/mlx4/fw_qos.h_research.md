# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw_qos.h

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/fw_qos.h`
- Purpose: Public declarations and API documentation for mlx4 QoS firmware operations.
- Important symbols/configuration: `MLX4_NUM_UP`, `MLX4_NUM_TC`, `MLX4_DEFAULT_QOS_PRIO`, `MLX4_VPP_DEFAULT_VPORT`, `struct mlx4_vport_qos_param`, and the exported QoS command prototypes.
- Dependencies: Includes mlx4 command/device headers and is implemented by `fw_qos.c`.
- Integration role: Serves as the public contract for mlx4 QoS consumers. The block comments capture operational preconditions such as “port type must be set”, “no QPs open”, and array semantics per traffic class or priority.
- Risks: Very little validation is visible in the implementation, so these comments are effectively part of the ABI contract. Mis-sized arrays or invalid sequencing are caller hazards.
- Study notes: The comments are high-value here; they explain firmware expectations that the code mostly assumes rather than enforces.
