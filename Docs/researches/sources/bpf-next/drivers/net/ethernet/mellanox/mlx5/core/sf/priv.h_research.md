# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/priv.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/priv.h`
Purpose: private SF-internal declarations shared across SF implementation files.

Important symbols/configuration: prototypes for SF alloc/dealloc, HCA enable/disable, software-to-hardware ID translation, and hardware-table helpers.

Dependencies/integration: used within `core/sf/*`.

Risks: none.

Study notes: thin glue header, keeping SF-private APIs out of broader mlx5 headers.
