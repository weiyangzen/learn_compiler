# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_std_stats.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ethtool_std_stats.sh`
Purpose: verify standard `eth-ctrl`, `eth-mac`, and `pause` counter groups. Core helper `traffic_test()` snapshots counters, sends crafted traffic with Mausezahn, re-reads counters, and applies exact or lower-bound checks; tests cover error counters, collision counters, broadcast/multicast tx/rx octet/packet counts, and pause frames. Risk/study note: many counters are treated as exact-zero or monotonic lower bounds, so behavior on partially conformant drivers is surfaced as xfail/skip via KTAP.
