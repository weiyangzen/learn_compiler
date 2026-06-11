# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/setup.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/setup.c`
- Purpose: validates AF_XDP queue parameters and opens/closes dedicated XSK receive/transmit queue objects on a channel.
- Important symbols: `mlx5e_validate_xsk_param()` enforces chunk-size and queue-mode constraints; `mlx5e_open_xsk()` creates RX CQ, XSK RQ, TX CQ, and dedicated XSK XDPSQ; `mlx5e_activate_xsk()/deactivate_xsk()` synchronize enable state with recovery/NAPI.
- Dependencies: channel param builders, CQ/RQ/XDPSQ open/close helpers, queue mode checks (`legacy` vs `striding RQ`), XDP RXQ registration, and health/recovery hooks.
- Integration role: the operational half of AF_XDP support after `pool.c` stages a pool; it instantiates actual hardware/software queues for a bound pool.
- Risks: validation depends on `rqo->xsk` already being attached; activation/deactivation must coordinate with ICOSQ recovery and NAPI to avoid reposting RX WQEs during teardown.
- Study notes: separate `xsksq` is a deliberate isolation design so a disabled/re-enabled pool cannot receive stale completions from an older pool binding.
