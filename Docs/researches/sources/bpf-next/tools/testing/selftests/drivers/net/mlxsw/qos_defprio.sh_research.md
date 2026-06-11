# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_defprio.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/qos_defprio.sh`
- Purpose: validates ingress default-priority classification for non-IP traffic using per-priority receive counters.
- Key symbols/config: `__test_defprio()` programs `dcb app ... default-prio`, sends ARP replies with Mausezahn, and checks `rx_frames_prio_$prio` counters. `test_defprio()` covers both one-to-one mappings and coexistence with an already-installed default priority.
- Dependencies/integration: uses `lib.sh`, `dcb`, `ethtool_stats_get`, `busywait`, and a simple host/switch topology.
- Risks/study notes: the test assumes exact packet counts and minimal background noise. It is narrowly focused on default-priority classification, not queue scheduling.
