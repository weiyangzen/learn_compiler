# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen2_engine_cs.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen2_engine_cs.c`
Purpose: low-level command streamer helpers for gen2/gen4/gen5 engines: flush emission, breadcrumb emission, batch-buffer start, and IRQ mask programming.
Key symbols: `gen2_emit_flush`, `gen4_emit_flush_rcs/vcs`; `__gen2_emit_breadcrumb()` with gen2/gen5 variants; `i830_emit_bb_start`, `gen2_emit_bb_start`, `gen4_emit_bb_start`; `gen2_irq_enable/disable`, `gen5_irq_enable/disable`.
Dependencies/integration: writes MI commands directly via `intel_ring_begin/advance`, uses GT scratch/HWS addresses, and manipulates engine/global interrupt mask registers.
Risks/study notes: many routines encode hardware workarounds explicitly, especially `gen4_emit_flush_rcs()` and i830 TLB-eviction logic; batch-start security bits vary by generation, so ABI-visible execution semantics depend on these helpers.
