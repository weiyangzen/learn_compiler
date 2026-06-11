# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.h

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.h`
- Purpose: RX-side AF_XDP function declarations.
- Important symbols: prototypes for MPWQE/cyclic allocation and SKB construction-from-CQE entry points.
- Dependencies: `en.h` for queue and CQE types.
- Integration role: narrow header consumed by queue setup and receive datapath code.
- Risks/study notes: no policy here; the interesting assumptions live in `rx.c`.
