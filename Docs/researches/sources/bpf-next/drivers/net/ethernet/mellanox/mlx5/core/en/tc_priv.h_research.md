# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_priv.h

Source group: `group-002557-d7776eca0a1a`
Grouped report: `Docs/researches/groups/group-002557-d7776eca0a1a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc_priv.h`
Purpose: internal TC offload state header shared across mlx5 Ethernet TC subsystems. Key symbols: flow flags enum (`OFFLOADED`, `SLOW`, `FAILED`, `TUN_RX`, etc.), `mlx5e_tc_flow_parse_attr` for parsed match/action state, and `mlx5e_tc_flow` as the central object linking rules, encap/decap resources, peer flows, completions, attrs, and chain mapping; memory-ordering helpers `flow_flag_set/test/clear` enforce flag/data visibility. Dependencies/integration: pulls in `en_tc.h` and action parsing, and is the common contract used by CT, tunnel, encap, and generic rule-offload code. Risks/study notes: many embedded lists/refcounts/completions mean lifecycle bugs would cascade across subsystems; the flag helpers are worth studying because they encode the intended synchronization model.
