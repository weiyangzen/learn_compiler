# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/tun.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/tun.c`
- `Purpose:` Tunnel encap/decap parse-state handling.
- `Key symbols:` `tc_act_can_offload_tun_encap()`, `tc_act_parse_tun_encap()`, `tc_act_parse_tun_decap()`.
- `Dependencies / integration:` Stores `act->tunnel` in parse state and flips `encap`/`decap` flags for later actions like mirred/goto/MPLS/sample.
- `Risks / study notes:` Encap validation only checks non-NULL tunnel attributes; deeper tunnel compatibility is deferred elsewhere.
