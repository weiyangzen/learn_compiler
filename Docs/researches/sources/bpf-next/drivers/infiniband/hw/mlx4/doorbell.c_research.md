# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/doorbell.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/doorbell.c`
- Purpose: manages user doorbell page pinning/mapping and reuse within an mlx4 ucontext.
- Key symbols/deps: `mlx4_ib_db_map_user`, `mlx4_ib_db_unmap_user`, and `struct mlx4_ib_user_db_page`; depends on `ib_umem_get`, SG DMA address extraction, and a per-ucontext list protected by `db_page_mutex`.
- Risks/study notes: mapping is page-granular and refcounted by aligned virtual page; the code assumes a valid single-page DMA address from the first SGL entry, so the contract with `ib_umem_get()` matters for correctness.
