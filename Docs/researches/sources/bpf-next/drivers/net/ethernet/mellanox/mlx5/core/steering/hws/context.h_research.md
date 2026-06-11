# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/context.h`
- Purpose: public context structure and flag definitions.
- Key data: `mlx5hws_context` owns device/cap pointers, PD, STC pool, per-queue action STE pools, delayed cleanup work, common shared resources, caches, locks, send queues, BWC queue locks, table list, debug info, peer context map, and vport state.
- Important enums: `mlx5hws_context_flags` separate HWS/private-PD/BWC/native support; `mlx5hws_context_shared_stc_type` enumerates shared STC slots currently used for decap-L3 and double-pop.
- Integration helpers: inline predicates expose BWC/native support checks; prototypes expose reparse-capability helpers.
- Risks: this header exposes a very large mutable struct, so many implementation files are tightly coupled to context layout.
- Study notes: pairing this with `context.c` and `action.h` explains common resource ownership like default/shared STCs and default miss tables.
