# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/hw_stats_l3.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/hw_stats_l3.sh`
- Purpose: minimal wrapper to test L3 hardware stats monitor support on a no-cable port.
- Key symbols/config: `l3_monitor_test()` delegates entirely to `hw_stats_monitor_test $swp l3`.
- Dependencies/integration: depends on `NETIF_NO_CABLE` and `lib.sh`.
- Risks/study notes: almost all logic lives in shared helpers; this file is best read as a registration stub.
