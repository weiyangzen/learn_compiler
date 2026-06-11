# Research: sources/bpf-next/include/trace/events/writeback.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/writeback.h`
- Purpose: comprehensive writeback tracepoint set covering dirtying, inode/folio transitions, cgroup writeback routing, writeback work items, throttling, and dirty-state accounting.
- Important symbols/config: `show_inode_state` and `WB_WORK_REASON` expose large flag/enum surfaces; many reusable event classes (`writeback_folio_template`, `writeback_dirty_inode_template`, `writeback_work_class`, `wbc_class`, etc.); helper functions `__trace_wb_assign_cgroup` and `__trace_wbc_assign_cgroup` are compiled only when tracepoints are created and vary with `CONFIG_CGROUP_WRITEBACK`.
- Dependencies/integration: depends on backing-dev, folio/inode/writeback-control structs, global dirty accounting, and cgroup internals; this header is a primary ABI for writeback analysis.
- Risks/study notes: cgroup-related fields collapse to `1` when cgroup writeback is disabled, so tooling must treat them as configuration-dependent; event count and scope are large enough that selective enabling matters.
