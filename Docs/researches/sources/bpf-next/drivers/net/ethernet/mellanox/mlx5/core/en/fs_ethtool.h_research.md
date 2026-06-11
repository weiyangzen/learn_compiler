# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_ethtool.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_ethtool.h`
- Purpose: optional ethtool steering interface declarations for flow steering.
- Key symbols: allocation/init/cleanup APIs and ethtool RX hash/NFC setters/getters.
- Dependencies/integration: active only with `CONFIG_MLX5_EN_RXNFC`; otherwise returns `-EOPNOTSUPP` or no-ops.
- Risks/study notes: callers can compile against a uniform interface regardless of RXNFC support because stubs preserve signatures.
