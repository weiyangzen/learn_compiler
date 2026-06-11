# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/goto.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/goto.c`
- `Purpose:` Validates and parses `goto chain` actions.
- `Key symbols:` `validate_goto_chain()`, `tc_act_can_offload_goto()`, `tc_act_parse_goto()`, `tc_act_post_parse_goto()`.
- `Dependencies / integration:` Reads chain capabilities from eswitch or NIC chain managers, checks reformat/decap interaction, and sets `attr->dest_chain`.
- `Risks / study notes:` Backward-chain support is capability-dependent. Decap+goto and NIC mirroring+goto are rejected in post-parse, so action combinations matter beyond individual validation.
