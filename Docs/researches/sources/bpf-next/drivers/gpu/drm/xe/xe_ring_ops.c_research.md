# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ring_ops.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ring_ops.c`
- Purpose: emits ring command prologues/epilogues for scheduled jobs by engine class/platform.
- Important symbols: emit helpers for MI/PIPE_CONTROL/AUX invalidation, `__emit_job_gen12_*()` variants, migration-specific emitter, `has_aux_ccs()`, and `xe_ring_ops_get()`.
- Dependencies/integration: deeply tied to scheduler jobs, LRCs, engine class, GGTT/PPGTT, workarounds, and platform compression model. Writes command streams into ring buffers before dispatch.
- Risks: command ordering is correctness-critical. TLB flush, aux table invalidate, cache flush, and user-fence writes differ by engine class and platform; bugs here can cause hangs or stale mappings. `MAX_JOB_SIZE_DW` bounds every sequence.
- Study notes: this is the main submission preamble logic; compare per-engine differences rather than reading sequentially.
