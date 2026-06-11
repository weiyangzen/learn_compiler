# Research: sources/bpf-next/drivers/dma/idxd/debugfs.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/debugfs.c`
Debugfs support for IDXD, mainly exposing the hardware event log (EVL). `debugfs_evl_show()` walks the circular EVL using hardware head/tail, `dump_event_entry()` decodes both semantic fields and raw u64 slots, and init/remove helpers create a per-device debugfs subtree plus optional `event_log` file. Integration role is observability for EVL-capable hardware, complementing sysfs and perfmon. Risk/study note: EVL traversal logic depends on the hardware head/tail meaning and a processed/unprocessed heuristic; it is diagnostic, not part of functional completion handling.
