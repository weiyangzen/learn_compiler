# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/Makefile

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/Makefile`
Purpose: same compile-flag pattern for HWS steering subdirectory.

Important symbols/configuration: adds `-I$(src)/..`.

Dependencies/integration: Kbuild only.

Risks: none.

Study notes: keeps HWS code able to include nearby internal headers without deep relative paths.
