# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ethtool.h

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/ethtool.h`
- Purpose: declares ethtool stat descriptor structs and MAC statistic register offsets for v2.
- Important symbols/config: `struct xge_gstrings_stats`, `struct xge_gstrings_extd_stats`, and a flat list of hardware stat addresses (`TR64`..`TFRG`).
- Dependencies/integration: used only by `ethtool.c` through `main.h`.
- Risks/study notes: these offsets are part of the MAC stats ABI; any mismatch silently corrupts reported counters.
