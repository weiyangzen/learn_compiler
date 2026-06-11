# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_exceptions.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_exceptions.sh`
- Purpose: validates exception traps that should punt traffic for CPU handling or ICMP generation.
- Key symbols/config: tests MTU-too-small, TTL-too-small, multicast RPF failure, reject routes, unresolved neighbors, and IPv4/IPv6 LPM misses. `start_mcd()` / `kill_mcd()` bring up multicast routing support for RPF tests.
- Dependencies/integration: requires multicast daemons (`$MCD`, `$MC_CLI`), `lib.sh`, `tc_common.sh`, `devlink_lib.sh`, plus the routed topology.
- Risks/study notes: many assertions are based on observing returned ICMP packets via `tc` on `$h1`. The file also contains a visible variable mismatch in `__invalid_nexthop_test()` (`$flags` is used without being defined locally), so this script merits extra scrutiny if reused.
