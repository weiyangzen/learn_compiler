# Research: sources/bpf-next/tools/testing/selftests/drivers/net/ring_reconfig.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/ring_reconfig.py`
Purpose: exercises ethtool channel and ring parameter reconfiguration, including minimal-ring operation under live traffic. Important symbols: `channels()` iterates supported `{rx,tx,combined}` mixes at `1` and max counts; `_configure_min_ring_cnt()` reduces active channels to accelerate ring testing; `ringparam()` walks each ring parameter downward until the driver rejects further reductions, then optionally applies max values. Dependencies: `EthtoolFamily`, `GenerateTraffic`, `NetDrvEpEnv`, and deferred restoration helpers. Integration role: sanity-checks that accepted ethtool settings round-trip through netlink and still pass traffic. Risks/study notes: “min” discovery is empirical, not capability-driven; max-ring application explicitly tolerates OOM-like failures, so failures there are informational rather than strict regressions.
