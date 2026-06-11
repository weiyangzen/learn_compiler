# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_ets_strict.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_ets_strict.sh`
- Purpose: performance-oriented test of strict-priority scheduling under converged load.
- Key symbols/config: H1 traffic is tagged PCP 1, H2 PCP 2, both feeding shaped egress on `$swp3`. `switch_create()` programs LLDP ETS mappings, TBF shaping, bridge topology, and devlink pool thresholds. `test_ets_strict()` uses `measure_rate()` to compare isolated and contended throughput.
- Dependencies/integration: depends on `qos_lib.sh`, `devlink_lib.sh`, `lldptool`, advanced devlink buffer/pool helpers, and the defer framework.
- Risks/study notes: this is highly environment-sensitive and tuned around throughput thresholds rather than exact packet counts. It is a strong example of combining QoS config, buffering, and traffic generation in one test.
