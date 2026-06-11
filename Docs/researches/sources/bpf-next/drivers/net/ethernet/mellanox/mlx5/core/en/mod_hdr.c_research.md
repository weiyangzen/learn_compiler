# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.c`
- Deduplicates and lifetime-manages hardware modify-header objects. `struct mlx5e_mod_hdr_handle` caches a key of action bytes plus the resulting `struct mlx5_modify_hdr *`, with refcounting and a completion so concurrent attachers can wait for first allocation.
- Also manages dynamic action-buffer growth via `mlx5e_mod_hdr_alloc/dealloc/get_item`. Depends on firmware caps (`mlx5_modify_header_alloc/dealloc`), hashing over opaque action blobs, and `mod_hdr_tbl` locking. Risks: attach path uses asynchronous “placeholder then complete” semantics, so error cases collapse to `-EREMOTEIO` for waiters; action arrays are raw byte blobs, so size/accounting bugs would be subtle.
