# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.h`
- Declares port-buffer structures, feature macro `MLX5_BUFFER_SUPPORTED()`, change-bit flags, and query/manual-config APIs. `MLX5E_MAX_NETWORK_BUFFER` is 8 visible traffic buffers; total hardware buffers tracked here are 10 including internal buffers.
- Integration role: provides the data model for user-facing DCB buffer tuning code; semantics such as `headroom_size` vs `spare_buffer_size` are defined by the implementation.
