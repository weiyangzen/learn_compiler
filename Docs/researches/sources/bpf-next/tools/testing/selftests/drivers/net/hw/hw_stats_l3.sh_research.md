# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/hw_stats_l3.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/hw_stats_l3.sh`
Purpose: validate `ip stats set dev ... l3_stats on` offloaded counters on a VLAN-routed interface. Important lifecycle is topology/VRF/router setup, packet generators for rx/tx IPv4/IPv6, `_test_stats` counter-delta polling through `hw_stats_get`, plus re-enable/reapply/report-on-destroy paths (`respin_enablement`, `reapply_config`, `test_stats_report_*`, `test_double_enable`). Risk/study note: it assumes real hardware offload (`hw_stats_info.used=true`) and repeatedly tears down/rebuilds L3 config to probe driver state retention.
