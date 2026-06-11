# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/Makefile

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/Makefile`
Purpose: build-time include-path adjustment for steering sources.

Important symbols/configuration: `subdir-ccflags-y += -I$(src)/..` adds parent directory headers to compile flags.

Dependencies/integration: Kbuild only.

Risks: none.

Study notes: indicates steering code expects to include mlx5 core headers via parent-relative paths.
