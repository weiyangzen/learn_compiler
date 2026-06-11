# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/params.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/params.c`
- Central parameter calculator/builder for RX/TX queues, especially striding RQ/MPWQE/XSK geometry. It computes page shift, UMR mode (`ALIGNED`, `UNALIGNED`, `OVERSIZED`, `TRIPLE`), WQE sizes, stride counts, linear vs non-linear SKB feasibility, queue lengths, stop room, CQ/SQ/RQ register fields, and SHAMPO/LRO-related sizing.
- This file is a dense integration hub: firmware capabilities, XDP/XSK, page-pool behavior, MTU/headroom math, kTLS/IPsec/PSP, CQE compression, and HW register encodings all meet here. Main risks are silent off-by-one/overflow geometry bugs, capability-dependent branches that change queue layout, and many WARN-based “should never happen” invariants that protect hardware ABI assumptions.
