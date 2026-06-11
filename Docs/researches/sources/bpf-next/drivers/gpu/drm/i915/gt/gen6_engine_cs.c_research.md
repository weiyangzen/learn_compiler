# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_engine_cs.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_engine_cs.c`
Purpose: generation 6/7/HSW engine command-streamer backend for flushes, breadcrumbs, batch start, and IRQ control, including several PIPE_CONTROL workarounds.
Key symbols: `gen6_emit_post_sync_nonzero_flush()` is the SNB workaround core; `gen6_emit_flush_rcs`, `gen6_emit_flush_xcs/vcs`, `gen7_emit_flush_rcs`; breadcrumb emitters for RCS/XCS; `gen6_emit_bb_start` and `hsw_emit_bb_start`; IRQ mask helpers.
Dependencies/integration: relies on PIPE_CONTROL, MI_FLUSH_DW, engine scratch offsets, ring submission helpers, and GT/PM IRQ masking.
Risks/study notes: this file is workaround-heavy and hardware-ordering-sensitive; invalidation often requires post-sync writes and CS stalls; HSW batch-start security bits differ from gen6; many higher layers assume these helpers correctly serialize cache/TLB state before seqno writes.
