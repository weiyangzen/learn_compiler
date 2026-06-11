# Research: sources/bpf-next/drivers/ufs/host/ufs-mediatek-trace.h

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek-trace.h`
- Purpose: defines tracepoints for MediaTek UFS events and clock scaling.
- Important symbols: `TRACE_EVENT(ufs_mtk_event)` records `(type, data)` pairs; `TRACE_EVENT(ufs_mtk_clk_scale)` records clock name, direction, and rate; `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` make the header self-generating for trace infrastructure.
- Dependencies/integration: included with `CREATE_TRACE_POINTS` once in `ufs-mediatek.c`; consumers can observe runtime errors and scaling behavior via ftrace/tracefs.
- Risks: output is compact and numeric, so useful interpretation still depends on the driver’s event enums and logs.
- Study notes: tracepoints are one of the few stable observability surfaces in this subset.
