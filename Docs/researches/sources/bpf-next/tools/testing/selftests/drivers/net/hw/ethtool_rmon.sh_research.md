# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_rmon.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_rmon.sh`
Purpose: validate RMON RX/TX histogram buckets by sending traffic sized to hit each advertised bucket and checking JSON counter deltas. Important helpers are `ensure_mtu`, `bucket_test`, and `rmon_histogram`, with KTAP plan size derived from actual bucket count. Risk/study note: large bucket sizes may require raising MTUs on both peers, and unsupported buckets are skipped/xfail rather than normalized.
