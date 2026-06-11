# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_lib.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_lib.sh`
- Purpose: shared rate-measurement helper library for QoS tests.
- Key symbols/config: `measure_rate()` samples host and switch ethtool counters over 10-second windows until ingress exceeds a hardcoded 2 Gbps minimum, then returns ingress/egress rates. `check_rate()` is its threshold gate.
- Dependencies/integration: assumes callers provide `ethtool_stats_get`, `rate`, `humanize`, and traffic already running.
- Risks/study notes: the helper has a small diagnostic bug: `check_rate()` prints `$ir` instead of the local `$rate`. Logic is still straightforward and central to throughput-based QoS tests.
