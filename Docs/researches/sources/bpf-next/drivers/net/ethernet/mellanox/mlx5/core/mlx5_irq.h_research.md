# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mlx5_irq.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mlx5_irq.h`
- Purpose: declarations for IRQ table management and vector request/release helpers.
- Key symbols: table init/create/destroy APIs, `mlx5_ctrl_irq_request/release`, vector request helpers, affinity helpers, `MLX5_COMP_EQS_PER_SF`.
- Dependencies/integration: used by main driver bring-up and SF-related IRQ allocation; config-gated affinity helpers degrade to `-EOPNOTSUPP` or plain release behavior without `CONFIG_MLX5_SF`.
- Risks: header only; caller expectations differ by config.
- Study notes: good map of IRQ services the rest of core can consume.
