# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_smfs.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_smfs.c`
- `Purpose:` SMFS backend for CT offload using DR matchers/rules/actions.
- `Key symbols:` `mlx5_ct_fs_smfs_fill_mask()`, matcher get/put helpers, `mlx5_ct_fs_smfs_ct_rule_add()/del()/update()`, `fs_smfs_ops`.
- `Dependencies / integration:` Builds protocol/IP-specific masks, creates a forwarding action to post-CT, and adds a per-rule counter action.
- `Risks / study notes:` Matcher priorities are allocated from gaps in a sorted used list; this preserves compact priority space but makes matcher reuse logic important. Update recreates the rule on the same matcher rather than modifying in place.
