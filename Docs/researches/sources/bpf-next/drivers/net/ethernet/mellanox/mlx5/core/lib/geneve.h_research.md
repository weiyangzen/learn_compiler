# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/geneve.h`
- Purpose: opaque GENEVE TLV-object API.
- Key symbols: create/destroy plus add/delete TLV option functions taking `struct geneve_opt`.
- Dependencies/integration/risks: eswitch-only; stubs in non-eswitch builds hide the feature by returning `NULL`/success, so callers should not treat `NULL` as a hard failure unless eswitch support is required.
