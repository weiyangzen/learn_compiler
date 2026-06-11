# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.h`
- Purpose: public crypto key/dek pool API.
- Key symbols: acceleration-purpose enum aliases (`TLS`, `IPSEC`, `MACSEC`, `PSP`), raw `mlx5_create_encryption_key()` / `mlx5_destroy_encryption_key()`, pooled `mlx5_crypto_dek_pool_*`, per-DEK create/destroy, ID accessor, and global pool capability init/cleanup.
- Dependencies/integration/risks: purpose IDs map directly to firmware object purposes, so callers must use matching offload type; header exposes opaque structs to keep pool internals private.
