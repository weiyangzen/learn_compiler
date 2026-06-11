# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_range_scale.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_range_scale.sh`
- Purpose: helper library for scaling tc port-range rules and verifying hardware offload counts.
- Key symbols/config: `port_range_rules_create()` emits a batch file of varying UDP destination ranges; `__port_range_test()` counts `in_hw == true` tc filters.
- Dependencies/integration: expects surrounding code to provide `NETIFS`, `check_err_fail`, and `tc_offload_check`.
- Risks/study notes: like other `*_scale.sh` helpers, this is not a standalone runner. It is oriented around bulk insertion behavior rather than datapath validation.
