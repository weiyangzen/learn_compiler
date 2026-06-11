# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_police_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_police_scale.sh`
- Purpose: generic helper for policer scale tests by attaching one police action per IPv6-destination flower rule on ingress.
- Key symbols/config: `tc_police_rules_create` writes a `tc -b` batch with `action police rate 10mbit burst 100k conform-exceed drop/ok`; `__tc_police_test` counts `options.in_hw == true`; `tc_police_setup_prepare` and cleanup provide the one-host/one-switch topology.
- Dependencies / study notes / risks: expects generation-specific wrappers to supply target counts; depends on `tc_offload_check`, `jq`, and shared VRF helpers. Unlike `tc_flower_scale.sh`, there is no traffic validation helper here.
