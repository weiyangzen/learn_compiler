# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_types.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_types.h`
- Purpose: central internal type and helper header for mlx5 software steering.
- Important symbols: global limits (`DR_RULE_MAX_STES`, `DR_ACTION_MAX_STES`, `DR_STE_SIZE`); capability bits (`enum mlx5dr_ste_ctx_action_cap`); action/type enums; all match parameter structs (`mlx5dr_match_spec`, `misc*`); core objects (`mlx5dr_domain`, `mlx5dr_table`, `mlx5dr_matcher`, `mlx5dr_rule`, `mlx5dr_action`, `mlx5dr_ste_htbl`, `mlx5dr_ste_build`); command capability struct `mlx5dr_cmd_caps`; many internal API declarations.
- Dependencies: pulls in Linux mlx5 headers, flow-steering core headers, and debug support. Most other SW steering files depend on this header.
- Integration role: shared contract tying together builders, action encoders, table/matcher/rule objects, memory pools, firmware command wrappers, and send-ring infrastructure.
- Risks: the structs encode ownership and lifetime rules but use plain counters/inline helpers in several places; match-building code elsewhere mutates these match structs after consuming fields; the header mixes public-ish internal APIs with layout-critical constants, so changes have broad blast radius.
- Study notes: for repository study, this file is the architecture map. Reading `mlx5dr_domain`, `mlx5dr_table`, `mlx5dr_matcher`, `mlx5dr_rule`, and `mlx5dr_action` in sequence gives the full object model.
