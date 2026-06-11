# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/mlx5hws.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/mlx5hws.h`
- Purpose: public HWS API and type model for contexts, tables, matchers, rules, actions, and BWC helpers.
- Important symbols/config: enums define table types, action types, action flags, matcher modes, insertion/distribution modes, queue actions, and rule/action payload formats; `mlx5hws_is_supported()` checks the two capability bits required for HWS; APIs expose both asynchronous rule insertion and blocking BWC wrappers.
- Dependencies/integration: this is the main contract used by `fs_hws.c` and backed by the internal matcher/rule/action/table code in this subset.
- Risks/study notes: many actions expose caller-managed offsets into shared resources, and the header explicitly warns those offsets must remain unique; useful reading order is context/table APIs, then matcher/rule APIs, then the action constructors, then the BWC helpers.
