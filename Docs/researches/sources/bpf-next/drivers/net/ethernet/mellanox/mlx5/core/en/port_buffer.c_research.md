# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port_buffer.c`
- Implements manual port buffer management for DCB/PFC use cases. It reads PBMC state into `struct mlx5e_port_buffer`, calculates xoff/xon thresholds from cable length, MTU, and link speed, updates shared buffer pool sizing (`SBPR`) and per-buffer pool assignment (`SBCM`), and optionally updates prio→buffer mapping.
- Key policy logic is `select_sbcm_params()` plus `update_buffer_lossy()`: a buffer becomes lossless if any mapped priority has PFC/global pause, and lossless buffers must stay large enough for threshold math. Risks: unit conversions between bytes and buffer cells, interdependence between headroom and shared pool capacity, and multiple mutable inputs (`PFC`, `prio2buffer`, `cable_len`, `size`) that can invalidate each other.
