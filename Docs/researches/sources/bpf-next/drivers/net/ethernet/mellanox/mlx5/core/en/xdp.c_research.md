# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.c`
Purpose: mlx5 XDP implementation covering RX program execution, XDP_TX/REDIRECT handling, XSK metadata hooks, XDPSQ transmission, CQ completion, and maximum-MTU calculation for linear XDP RX. Key symbols: `mlx5e_xdp_handle()`, `mlx5e_xmit_xdp_frame{,_mpwqe}()`, metadata ops (`mlx5e_xdp_metadata_ops`, `mlx5e_xsk_tx_metadata_ops`), CQ poll/free helpers, `mlx5e_xdp_xmit()`, and `mlx5e_set_xmit_fp()`. Dependencies/integration: uses page-pool, AF_XDP/XSK metadata APIs, BPF/XDP core, doorbell/WQE helpers from `txrx.h`, and driver queue state; it is the fast-path bridge from RX completions to in-driver or redirected packet transmission. Risks/study notes: the code carefully distinguishes page-pool memory from XSK UMEM copies, MPWQE cannot send fragmented packets, DMA map/unmap symmetry is spread across enqueue/completion paths, and explicit flush/doorbell semantics matter for correctness and latency.
