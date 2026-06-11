# Research: sources/bpf-next/tools/testing/selftests/drivers/net/gro.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/gro.py`
Purpose: broad GRO conformance suite plus GRO capacity probing across SW GRO, HW GRO, and LRO modes and multiple protocols (`ipv4`, `ipv6`, `ipip`, `ip6ip6`). Important symbols are helper setup functions for MAC resolution, ethtool feature flips, queue isolation/count control, `_run_gro_bin()` for the external `gro` helper, the variant generators `_gro_variants()` / `_capacity_variants()`, and `test_gro_capacity()` which correlates helper output with qstats. Dependencies are heavy (`NetDrvEpEnv`, remote execution, `ethtool`, `ip`, qstats, optional XDP workaround); risk note: retries intentionally mask GRO flakiness and some slow-machine failures are ignored by policy.
