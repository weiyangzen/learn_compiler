# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_hmfs.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_hmfs.c`
- `Purpose:` HMFS backend for CT offload using HWS BWC matchers/rules and shared HWS actions.
- `Key symbols:` `struct mlx5_ct_fs_hmfs`, `struct mlx5_ct_fs_hmfs_matcher`, `mlx5_ct_fs_hmfs_matcher_get()/put()`, `mlx5_ct_fs_hmfs_ct_rule_add()/del()/update()`.
- `Dependencies / integration:` Requires HWS-backed CT/NAT/post-CT tables; builds per-protocol/per-IP-version matchers and attaches counter/modify-header/fwd/last actions.
- `Risks / study notes:` Matcher index scheme is static (`ipv4 x {tcp,udp,gre}`), so protocol coverage is intentionally limited. Update only swaps rule actions, not the matcher, implying match shape is fixed after creation.
