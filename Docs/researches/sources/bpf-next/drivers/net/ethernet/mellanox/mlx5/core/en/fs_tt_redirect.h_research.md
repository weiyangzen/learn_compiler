# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs_tt_redirect.h`
- Purpose: exported interface for the traffic-type redirect helper tables.
- Key symbols: destroy helper `mlx5e_fs_tt_redirect_del_rule`, UDP and ANY create/destroy/add-rule prototypes.
- Dependencies/integration: consumed by feature code that wants to steer subsets of TTC traffic to dedicated TIRs.
- Risks/study notes: header is intentionally narrow; lifetime management relies on the refcounting implemented in the C file.
