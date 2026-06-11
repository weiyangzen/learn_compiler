# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.h`
- Purpose: AF_XDP TX-side declarations.
- Important symbols: `mlx5e_xsk_wakeup()` and `mlx5e_xsk_tx()`.
- Dependencies: `en.h`.
- Integration role: small shared interface for ndo-xsk-wakeup and TX polling code.
- Risks/study notes: behavior is entirely in `tx.c`.
