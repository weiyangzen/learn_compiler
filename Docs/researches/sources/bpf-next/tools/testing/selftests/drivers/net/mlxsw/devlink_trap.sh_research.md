# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap.sh`
- Purpose: stress test for trap handling during device teardown/reload while a trap is actively firing.
- Key symbols/config: `dev_del_test()` sends endless multicast-source traffic from `$h1`, forces trap action `trap` for `source_mac_is_multicast`, then repeatedly `devlink_reload`s and rebuilds topology.
- Dependencies/integration: uses `tc_common.sh`, `lib.sh`, `devlink_lib.sh`; depends on `MZ`, `devlink_trap_action_set()`, `devlink_reload()`, and harness setup/cleanup helpers.
- Risks/study notes: the test’s value is in exercising teardown races, not precise counter assertions. The long `sleep 20` after reload is a deliberate synchronization point and likely a runtime bottleneck.
