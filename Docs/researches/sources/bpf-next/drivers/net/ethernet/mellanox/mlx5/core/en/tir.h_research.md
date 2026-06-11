# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tir.h

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tir.h`
Purpose: public API for TIR builders and `mlx5e_tir` objects. Key symbols: RSS parameter structs, builder allocation/build calls, `struct mlx5e_tir`, and `mlx5e_tir_get_tirn()`. Dependencies/integration: consumers can assemble receive-dispatch policy without touching raw command buffers. Risks/study notes: the header is intentionally thin; validation lives in `tir.c`, so callers must choose compatible builder sequences and create-vs-modify mode.
