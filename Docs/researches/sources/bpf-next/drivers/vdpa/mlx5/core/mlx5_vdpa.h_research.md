# Research: sources/bpf-next/drivers/vdpa/mlx5/core/mlx5_vdpa.h

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/core/mlx5_vdpa.h`
Central shared header for mlx5 vDPA: defines MR/resource/control-VQ state, queue-group enums, async command wrapper `mlx5_vdpa_async_cmd`, and the main `struct mlx5_vdpa_dev`. It is the ABI between `mr.c`, `resources.c`, and `mlx5_vnet.c`; especially important are `mlx5_vdpa_mr_resources`, `mlx5_control_vq`, and `group2asid` mapping across queue groups. Study notes: the design already anticipates multiple address spaces (`MLX5_VDPA_NUM_AS`) and separate descriptor/data/control queue groups.
