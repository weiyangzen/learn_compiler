# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/resource_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/resource_scale.sh`
- Purpose: top-level Spectrum-2 scale-test orchestrator that iterates multiple resource families, runs success and overflow modes, and reloads the device between runs.
- Key symbols/config: `ALL_TESTS` list, dynamic `source ${current_test}_scale.sh`, per-test `*_setup_prepare`, `*_test`, optional `*_traffic_test`, and `*_cleanup`; `mlxsw_only_on_spectrum 2+` gates execution.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, `../mlxsw_lib.sh`; cleanup always `devlink_reload`s to avoid router aborts. This file is orchestration glue and assumes each sourced scale helper follows the shared naming contract.
