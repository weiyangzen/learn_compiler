# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_restrictions.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_restrictions.sh`
- Purpose: negative/positive restriction matrix for mlxsw tc offload rules around shared blocks, redirect, multi-mirror, matchall placement, sample, and police action limits.
- Key symbols/config: notable tests are `shared_block_drop_test`, `egress_redirect_test`, `multi_mirror_test`, `matchall_*`, `police_limits_test`, and `multi_police_test`; `mlxsw_only_on_spectrum 1` gates one sample restriction.
- Dependencies / study notes / risks: sources `tc_common.sh`, `lib.sh`, `devlink_lib.sh`, `mlxsw_lib.sh`; requires `check_tc_shblock_support`. This file is valuable for driver policy constraints rather than datapath correctness.
