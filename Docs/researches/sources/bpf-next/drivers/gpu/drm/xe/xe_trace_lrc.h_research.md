# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_trace_lrc.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_trace_lrc.h`
- Purpose: tracepoint header for logical ring context timestamp updates.
- Important symbols: single `TRACE_EVENT(xe_lrc_update_timestamp)` logging `lrc`, old/new `ctx_timestamp`, `lrc->fence_ctx.name`, and device name via `gt_to_xe((lrc)->fence_ctx.gt)`.
- Dependencies/integration: depends on `xe_gt_types`, `xe_lrc`, `xe_lrc_types`; useful for tracking context progress/accounting updates at the LRC layer.
- Risks/study notes: output is intentionally narrow; if timestamp anomalies matter, this event likely needs to be correlated with exec/scheduler traces elsewhere.
