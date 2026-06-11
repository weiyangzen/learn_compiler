# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_police_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_police_scale.sh`
- Purpose: Spectrum-2 target calculator for policer scale tests.
- Key symbols/config: `tc_police_get_target()` uses `global_policers single_rate_policers`.
- Dependencies / study notes / risks: sources `../tc_police_scale.sh`; trivial wrapper, but clarifies the devlink resource name that bounds offloaded `police` actions.
