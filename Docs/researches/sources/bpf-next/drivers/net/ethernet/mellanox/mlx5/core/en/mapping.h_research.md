# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.h`
- Declares the generic mapping API and documents the critical delayed-removal rationale: prevent quick remove/add reuse from making old hardware-marked packets resolve to new software meaning.
- Integration role: used anywhere mlx5 needs stable small IDs for hardware metadata. Study note: the comments are the main contract for concurrency and correctness; the header intentionally exposes no struct internals.
