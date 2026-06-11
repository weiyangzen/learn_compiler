# Research: sources/bpf-next/drivers/md/dm-vdo/dump.c

Source group: `group-002085-c31cc75318e0`
Grouped report: `Docs/researches/groups/group-002085-c31cc75318e0_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/dump.c`
- Purpose: implements debug dump/reporting for live VDO state, usable from dm messages or shutdown paths.
- Main behavior: `vdo_dump()` parses textual dump options and delegates to `do_dump()`, which logs queue state, hash zones, data_vio pool contents, VDO status, and memory usage. `vdo_dump_all()` forces all categories.
- Option model: bitflag enums define selectable categories, with `DEFAULT_DUMP_FLAGS` covering queues and VDO status unless an option sets `FLAG_SKIP_DEFAULT`. Accepted names include `viopool`, `vdo`, `pools`, `queues`, `threads`, `default`, and `all`.
- Data-vio inspection: `dump_data_vio()` emits compact per-VIO state including PBN/LBN/duplicate PBN, flush generation, current operation, completion state, and short flag encoding from `encode_vio_dump_flags()`. `dump_vio_waiters()` traverses wait queues to show blocked VIO chains.
- Integration role: depends on `dedupe` for hash-zone dumps, `data-vio`/pool helpers for outstanding requests, `funnel-workqueue` and thread infrastructure for queue dumps, and VDO/global memory logging.
- Risks/study notes: output is intentionally terse and log-heavy; in large failure scenarios this can flood logs. Several static buffers in `dump_data_vio()` assume dump execution is effectively serialized, which is acceptable for diagnostics but worth remembering if dump paths are expanded.
