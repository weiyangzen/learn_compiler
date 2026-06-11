# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/pool.c`
- Purpose: lifecycle management for AF_XDP buffer pools bound to mlx5e channels, including DMA mapping, pool registration, and open/close of XSK RX/TX objects.
- Important symbols: `mlx5e_xsk_enable_locked()` is the main attach path; `mlx5e_xsk_disable_locked()` is the symmetric detach path; `mlx5e_build_xsk_param()` extracts `headroom`, `chunk_size`, and `unaligned`.
- Dependencies: `xsk_pool_dma_map/unmap`, `mlx5e_open_xsk()/close_xsk()`, `mlx5e_build_xsk_channel_param()`, `mlx5e_validate_xsk_param()`, NAPI/queue state bits, and channel reopen/update helpers.
- Integration role: this is the `.ndo_bpf` pool-setup backend exposed via `mlx5e_xsk_setup_pool()`. It bridges userspace AF_XDP pool binding into mlx5e channel state and hardware objects.
- Risks: enable/disable is stateful and lock-protected by `state_lock`; reference counting of `xsk->pools` is manual; some validation is deferred until open/XDP enable paths, but `validate_closed:` tries to catch invalid configs earlier.
- Study notes: there is explicit performance warning logic for oversize striding RQ UMR mode; closed-device and no-XDP-program cases intentionally only stage configuration instead of opening queues immediately.
