# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.c`
- Purpose: AF_XDP TX datapath and wakeup handling on the dedicated XSK XDP SQ.
- Important symbols: `mlx5e_xsk_wakeup()` schedules NAPI/async ICOSQ work when userspace wants TX progress; `mlx5e_xsk_tx()` consumes descriptors from `xsk_buff_pool`, maps them into mlx5 XDP TX, and records completion metadata; `mlx5e_xsk_tx_post_err()` injects NOP CQEs for ordered error completion.
- Dependencies: XSK TX descriptor APIs, indirect-call XDP TX backend from `en/xdp.h`, async ICOSQ/NAPI state bits, and optional XSK TX metadata completion support.
- Integration role: userspace AF_XDP send path; it is effectively the producer side feeding the XDP SQ from UMEM descriptors.
- Risks: completion order is preserved even on TX rejection by posting NOPs; metadata completion doubles FIFO bookkeeping; `xsk_tx_release()` only happens after flush/doorbell, so failure paths must still maintain descriptor accounting correctly.
- Study notes: the return expression `!(budget && work_done)` is subtle; it encodes whether the caller consumed full budget or hit a “need retry/stop” condition.
