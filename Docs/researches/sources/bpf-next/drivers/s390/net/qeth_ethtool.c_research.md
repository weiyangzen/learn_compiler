# Research: sources/bpf-next/drivers/s390/net/qeth_ethtool.c

Source group: `group-003163-b08e97f2bb8b`
Grouped report: `Docs/researches/groups/group-003163-b08e97f2bb8b_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_ethtool.c`
- Purpose: provides `ethtool_ops` for qeth statistics, queue/channel tuning, coalescing, ring parameters, tunables, driver info, and advertised link modes.
- Important symbols/configuration: `txq_stats[]` and `card_stats[]` define exported stat layout via offsets into `struct qeth_out_q_stats` and `struct qeth_card_stats`; `qeth_ethtool_ops` wires all handlers.
- Dependencies: uses `dev->ml_priv` as `struct qeth_card *`, queue arrays in `card->qdio.out_qs`, `netdev_priv(dev)` for `struct qeth_priv`, and kernel ethtool helpers like `ethtool_sprintf()`, `ethtool_op_get_ts_info()`, and link mode bit helpers.
- Integration role: maps qeth internal counters and queue controls onto standard Linux ethtool ABI; IQD devices get most of the coalescing and timestamp support.
- Risks: stat extraction assumes offsets point to `u64` fields; queue-count-based loops trust `card->qdio.no_out_queues` and non-NULL `out_qs`; `set_channels()` has hardware/policy constraints that reject reductions while running on IQD.
- Study notes: `qeth_set_ethtool_link_modes()` is policy-heavy and synthesizes supported/advertised modes from already-populated `card->info.link_info`, rather than querying PHY state here.
