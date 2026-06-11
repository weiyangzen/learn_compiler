# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/ntuple.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/ntuple.py`
Purpose: verify ethtool NFC/ntuple flow steering to RX queues across IPv4/IPv6, TCP/UDP, and different field combinations. Important symbols are `NtupleField`, `_setup_isolated_queue()` which constrains RSS so queue `0` is default and another queue is the steering target, `_ntuple_rule_add()`, and `_get_rx_cnts()` using queue stats deltas for validation. Dependencies are `EthtoolFamily`, `NetDrvEpEnv`, `NetdevFamily`, `socat` on the remote side, `ethtool`, and queue qstats; integration role is driver datapath steering verification via packet counters rather than payload inspection. Risks/study notes: queue isolation depends on driver support for channel changes and ntuple filters, traffic counts allow only coarse validation, and stats settling is explicitly handled because HW updates may lag.
