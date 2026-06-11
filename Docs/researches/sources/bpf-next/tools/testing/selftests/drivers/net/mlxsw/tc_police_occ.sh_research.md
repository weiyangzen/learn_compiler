# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_police_occ.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_police_occ.sh`
- Purpose: validates devlink policer occupancy accounting, including shared policers referenced by multiple filters.
- Key symbols/config: `tc_police_occ_get()` reads `global_policers single_rate_policers`; `tc_police_occ_test()` adds/removes standalone police actions and then two rules sharing `index 10`, checking occupancy deltas after each step.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib.sh`; this is purely a resource-accounting test and does not send traffic. Shared-index behavior is the main regression surface.
