# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit_types.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit_types.h`
- Purpose: shared types/constants for parallel submission scratch layout and exec-queue crash snapshots.
- Important symbols/configuration: workqueue status/type bit masks (`WQ_STATUS_*`, `WQ_TYPE_*`, `WQ_LEN_MASK`, `WQ_GUC_ID_MASK`, `WQ_RING_TAIL_MASK`); `PARALLEL_SCRATCH_SIZE`, `WQ_SIZE`, `WQ_OFFSET`; `struct guc_submit_parallel_scratch`; `struct xe_guc_submit_exec_queue_snapshot`.
- Dependencies/integration: used by submission code to program shared memory layout for MLRC/parallel queues and to format devcoredump/debug output.
- Risks/study notes: scratch layout is ABI-sensitive with GuC firmware; snapshot struct mixes scheduler, queue, LRC, and parallel-workqueue state, so additions must preserve capture/print/free consistency.
