# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tir.c

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tir.c`
Purpose: builder-style constructor/modifier for TIR (Transport Interface Receive) objects. Key symbols: `mlx5e_tir_builder`, helpers to build inline/direct-RQ, RQT, packet merge/LRO, RSS, direct, self-loopback block, and TLS contexts, plus `mlx5e_tir_init/destroy/modify()`. Dependencies/integration: wraps mlx5 core TIR create/modify/destroy commands and optionally registers TIRs in the device transport-domain list. Risks/study notes: builder mode (`modify` vs create) changes which command context and bitmasks are valid, hash-function mapping is limited to Toeplitz/XOR/none, and `mlx5e_tir_destroy()` relies on list state to skip locking for unregistered TIRs.
