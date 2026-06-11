# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/wr.h

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/wr.h`
- Purpose: inline helpers and prototypes for mlx5 send/recv WQE construction, especially wraparound-aware SQ copying.
- Important symbols: `MLX5_IB_SQ_UMR_INLINE_THRESHOLD`, `get_sq_edge()`, `handle_post_send_edge()`, `mlx5r_memcpy_send_wqe()`, plus prototypes for begin/finish/ring/post functions.
- Dependencies: `mlx5_ib.h` and fragment-buffer helpers such as `mlx5_frag_buf_get_wqe()` / `mlx5_frag_buf_get_idx_last_contig_stride()`.
- Integration role: shared low-level mechanics used by `wr.c` to copy variable-size WQE payloads while respecting fragment boundaries and 16-byte alignment.
- Risks: correctness depends on `seg` always being 16B aligned and `wqe_sz` being tracked in 16B units; off-by-one mistakes at SQ edges would corrupt subsequent WQEs.
- Study notes: `mlx5r_memcpy_send_wqe()` aligns only the final copied chunk to 16 bytes, preserving packed intermediate copies until the last fragment.
