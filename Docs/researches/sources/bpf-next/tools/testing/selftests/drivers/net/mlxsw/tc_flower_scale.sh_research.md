# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_flower_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/tc_flower_scale.sh`
- Purpose: generic offloaded flower-rule scale helper that inserts many IPv6-destination flower drops, checks `in_hw` status, and optionally sends traffic to sampled rules.
- Key symbols/config: `tc_flower_rules_create` writes a `tc -b` batch with handles `42$i`; `__tc_flower_test` counts offloaded flower rules from `tc -j -s`; `tc_flower_traffic_test` targets powers-of-two rule indices and checks per-handle packets.
- Dependencies / study notes / risks: standalone helper sourced by generation-specific wrappers; depends on `tc_offload_check`, `jq`, `MZ`, and VRF helpers. The count limit is capped at `65536` because it uses lower 16-bit IPv6 suffixes and tc priority space.
