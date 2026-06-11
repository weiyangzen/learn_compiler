# Research: sources/bpf-next/drivers/mtd/lpddr/lpddr_cmds.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/lpddr/lpddr_cmds.c`
- Generic LPDDR flash command-set implementation layered on PFOW/QINFO-discovered chips. Key pieces are `lpddr_cmdset()`, the shared-chip arbitration (`get_chip()`, `chip_ready()`, `put_chip()`), ready polling in `wait_for_ready()`, and MTD ops for read/write/erase/lock/point.
- It integrates with `qinfo_probe.c` via `struct lpddr_private`, `struct qinfo_chip`, and PFOW helpers/macros. Study notes: this file is mostly about chip-state coordination and suspend/resume arbitration across partitions; the main risk area is complex concurrency around `shared->writing`/`shared->erasing`, where mistakes would manifest as deadlocks or incorrect resume ordering.
