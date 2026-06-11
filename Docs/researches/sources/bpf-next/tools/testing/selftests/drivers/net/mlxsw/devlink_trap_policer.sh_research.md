# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_policer.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_policer.sh`
- Purpose: tests devlink trap policer limits and live policing behavior on the `blackhole_route` trap.
- Key symbols/config: `rate_limits_test()` / `burst_limits_test()` validate API bounds; `__rate_test()` measures received trap PPS and policer drop PPS; `__burst_test()` checks bounded burst admission. Group `l3_drops` is dynamically bound/unbound to a policer.
- Dependencies/integration: uses `adf_*` VRF/helpers and the defer framework from shared libs, plus `devlink_trap_rx_packets_get()` and `devlink_trap_policer_rx_dropped_get()`.
- Risks/study notes: long sampling windows (`sleep 10`) and traffic generation rate assumptions dominate runtime. This file is a strong example of the newer deferred-cleanup style used in some mlxsw tests.
