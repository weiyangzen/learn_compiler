# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_hw_stats.c`
- Purpose: snapshots hardware counters into monotonically increasing software counters, handling 32-bit and split 64-bit MMIO stats across many hardware blocks.
- Important symbols/configuration: `fbnic_hw_stat_rst32/rd32` and `fbnic_hw_stat_rst64/rd64` implement reset-relative accumulation; `fbnic_stat_rd64()` handles unstable upper/lower/upper reads with a degraded fallback; block-specific reset/read helpers cover TMI, TTI, RPC, RXB, per-queue RDE, PCIe, PHY, and MAC stats.
- Dependencies: register addresses from `fbnic_csr.h`, stats layouts from `fbnic_hw_stats.h`, and MAC-specific stat hooks via `fbd->mac`.
- Integration role: all ethtool hardware/PCIe/PHY stats and some debug/devlink reporting consume these accumulated counters. It also preserves continuity across resets by storing previous register snapshots.
- Risks: 64-bit split-counter reads can lose lower bits when counters advance too fast; the code explicitly warns and returns upper bits only in that case. Locking is split: most blocks use `hw_stats.lock`, but MAC stats rely on RTNL-based serialization after registration.
- Study notes: the design intentionally reports deltas from first observed hardware values rather than absolute register contents. `fbnic_get_hw_stats32()` is the cheaper fast path; `fbnic_get_hw_stats()` adds the 64-bit parts.
