# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_action_hw_stats.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_action_hw_stats.sh`
- Purpose: verifies mlxsw behavior for tc action hardware statistics modes: default, `immediate`, rejected `delayed`, and `disabled`.
- Key symbols/config: `hw_stats_test()` compares `devlink_resource_get "counters" "flow"` occupancy before/after adding a flower drop rule and checks packet counts; top-level tests vary `action ... hw_stats ...` arguments and expected counter occupancy.
- Dependencies / study notes / risks: sources `tc_common.sh`, `lib.sh`, `devlink_lib.sh`; requires `check_tc_action_hw_stats_support`. The key integration point is that `disabled` should consume no flow-counter resources and report zero matched packets in software stats.
