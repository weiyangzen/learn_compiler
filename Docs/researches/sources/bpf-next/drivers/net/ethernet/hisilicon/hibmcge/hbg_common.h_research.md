# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_common.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_common.h`
- Purpose: shared core types/constants/state definitions for `hibmcge`.
- Important symbols: enums for direction, TX state, NIC state bits, reset type; central structs `hbg_buffer`, `hbg_ring`, `hbg_dev_specs`, `hbg_irq_info`, `hbg_vector`, `hbg_mac`, `hbg_mac_filter`, `hbg_stats`, `hbg_priv`; packet head sizing constants and IRQ/vector counts.
- Dependencies/integration: includes networking, PCI, page-pool helpers, and `hbg_reg.h`; every driver component uses `hbg_priv` and the ring/buffer/state layouts defined here.
- Risks/study notes: `state` is a bitset shared across IRQ/work/reset paths; `hbg_stats` is large and many modules write into it directly; `hbg_ring` unions `head/ntc` and `tail/ntu`, so TX/RX code uses the same storage with different semantics.
