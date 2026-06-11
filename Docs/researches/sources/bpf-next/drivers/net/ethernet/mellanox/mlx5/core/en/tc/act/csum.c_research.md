# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/csum.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/csum.c`
- `Purpose:` Validates checksum-update actions for TC offload.
- `Key symbols:` `csum_offload_supported()`, `tc_act_can_offload_csum()`, `mlx5e_tc_act_csum`.
- `Dependencies / integration:` Requires `MOD_HDR` to already be present and only supports IPv4/TCP/UDP checksum flags.
- `Risks / study notes:` Parser itself is a no-op; all semantics are validation-only. Ordering with pedit matters because csum without prior header rewrite is rejected.
