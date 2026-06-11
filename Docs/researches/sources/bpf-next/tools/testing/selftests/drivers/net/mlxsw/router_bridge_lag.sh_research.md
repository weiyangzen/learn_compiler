# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/router_bridge_lag.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/router_bridge_lag.sh`
- Purpose: thin mlxsw wrapper around generic `router_bridge_lag.sh`, adding a devlink reload step and custom host enslave order for a “clean slate” LAG/bridge routing test.
- Key symbols/config: defines `ALL_TESTS` entries `config_*`, `ping_ipv4`, `ping_ipv6`; implements `config_devlink_reload` and several `config_enslave_*` helpers, then sets `EXTRA_SOURCE="source $lib_dir/devlink_lib.sh"` before sourcing the generic script.
- Dependencies / study notes / risks: integration is almost entirely through the sourced `router_bridge_lag.sh`; visible file only supplies mlxsw-specific sequencing. Behavior details beyond these wrappers are intentionally outside this file.
