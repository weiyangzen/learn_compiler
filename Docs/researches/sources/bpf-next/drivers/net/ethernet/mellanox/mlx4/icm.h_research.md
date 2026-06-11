# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/icm.h

Source group: `group-002550-9f3eeb7bc77a`
Grouped report: `Docs/researches/groups/group-002550-9f3eeb7bc77a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/icm.h`
- Purpose: Type definitions and inline iterators for mlx4 ICM chunks/tables.
- Important symbols/configuration: `MLX4_ICM_CHUNK_LEN`, `MLX4_ICM_PAGE_SHIFT`, `MLX4_ICM_PAGE_SIZE`; `struct mlx4_icm_buf`, `mlx4_icm_chunk`, `mlx4_icm`, `mlx4_icm_iter`; iterator helpers `mlx4_icm_first/last/next`, `mlx4_icm_addr`, `mlx4_icm_size`; table API declarations.
- Dependencies: Linux list/mutex/PCI headers and `struct mlx4_icm_table`/`mlx4_dev` definitions from broader mlx4 headers.
- Integration role: This header formalizes how the firmware mapping layer walks chunked DMA memory, abstracting coherent buffers and SG-backed pages behind a shared iterator.
- Risks: Iterator semantics depend on `chunk->nsg` meaning “DMA-mapped segments/pages actually available”; misuse before mapping would break traversal. The union between `sg[]` and `buf[]` makes the `coherent` flag semantically critical.
- Study notes: `mlx4_map_cmd()` in `fw.c` uses these iterators directly, so understanding `mlx4_icm_addr()` and `mlx4_icm_size()` is enough to follow firmware mapping command construction.
