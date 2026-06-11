# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/redirect_ingress.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/redirect_ingress.c`
- `Purpose:` Offloads redirect-to-internal-port-ingress actions for OVS internal ports.
- `Key symbols:` `tc_act_can_offload_redirect_ingress()`, `tc_act_parse_redirect_ingress()`, `mlx5e_tc_act_redirect_ingress`.
- `Dependencies / integration:` Requires destination to be an OVS master, source not to be an internal port, and prior `ptype=host`. Uses `mlx5e_set_fwd_to_int_port_actions()`.
- `Risks / study notes:` Must be the sole destination (`out_count == 0`); this is a tightly constrained action form.
