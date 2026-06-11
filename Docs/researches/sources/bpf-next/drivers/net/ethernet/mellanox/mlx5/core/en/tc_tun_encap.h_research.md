# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_encap.h

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_encap.h`
Purpose: declarations for tunnel encap/decap lifecycle and route-attachment helpers. Key symbols: `mlx5e_attach_encap()`, `mlx5e_detach_encap()`, `mlx5e_attach_decap()`, route attach/detach, bulk destination setup/unset, `mlx5e_dup_tun_info()`, `mlx5e_tc_set_attr_rx_tun()`, and init/cleanup for the FIB-tracking manager. Dependencies/integration: consumed by TC flow setup/teardown code and generic tunnel logic. Risks/study notes: thin API surface only; correctness relies on callers honoring the flow/attr lifetime and out-index semantics established in `tc_priv.h`.
