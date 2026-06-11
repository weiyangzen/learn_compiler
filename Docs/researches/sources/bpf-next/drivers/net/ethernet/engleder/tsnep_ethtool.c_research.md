# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_ethtool.c

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_ethtool.c`
- Purpose: ethtool support for TSNEP, including driver info, register dump, message level, statistics, RX flow classification access, timestamping info, and interrupt coalescing.
- Important symbols/configuration: stats string tables and packed stats structs; `TSNEP_STATS_COUNT`, `TSNEP_RX_QUEUE_STATS_COUNT`, `TSNEP_TX_QUEUE_STATS_COUNT`; queue-selection helpers `tsnep_get_queue_with_tx/rx`; exported `tsnep_ethtool_ops`.
- Dependencies: depends on `tsnep.h` state plus hardware register definitions from `tsnep_hw.h` such as `ECM_STAT`, `TSNEP_QUEUE(i)`, and `TSNEP_RX_STATISTIC`. Delegates RXNFC, self-tests, PHY ethtool operations, timestamping, and IRQ coalescing to other TSNEP subsystems.
- Integration role: user-facing observability/configuration layer for the TSNEP driver. It aggregates software counters from `adapter->tx/rx[]` and mixes in live hardware error counters from MMIO registers.
- Risks: stats collection is not visibly synchronized here, so reads may be approximate under load. Queue indexing for coalescing walks queues by presence of RX/TX rather than direct array position, which is correct but easy to misunderstand. Register dumps use raw `memcpy_fromio`, so exposed layout is tightly coupled to the hardware register map size calculation.
- Study notes: compare the stat names/struct order carefully; ethtool string order must match the binary layout copied into `data`. The per-queue coalescing behavior gives RX priority on combined queues, which is a meaningful policy choice.
