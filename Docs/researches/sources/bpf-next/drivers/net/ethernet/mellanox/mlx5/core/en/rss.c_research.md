# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rss.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rss.c`
- `Purpose:` Owns mlx5e RSS contexts: hash parameters, indirection table, indirect TIRs, backing RQT, enable/disable, and runtime reconfiguration.
- `Key symbols:` `struct mlx5e_rss`, `rss_default_config[]`, `mlx5e_rss_init()/cleanup()`, `mlx5e_rss_enable()/disable()`, `mlx5e_rss_set_rxfh()`, `mlx5e_rss_set_hash_fields()`, `mlx5e_rss_obtain_tirn()`. Refcounting allows shared RSS contexts.
- `Dependencies / integration:` Builds TIRs using `mlx5e_tir_builder_*`, stores traffic-type-specific hash fields, redirects the RQT via `rqt.c`, and exposes TIRNs to RX resource / flow-steering users. Optional inner RSS depends on `params.inner_ft_support`.
- `Risks / study notes:` `mlx5e_rss_set_rxfh()` applies partial state changes in-memory before HW programming, then rolls back by copying a saved clone if RQT redirect fails. Hash-field updates can partially succeed between outer and inner TIRs; code attempts rollback but explicitly documents revert failure risk.
