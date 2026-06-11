# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_memirq.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_memirq.h`
- Purpose: public API for memory-based interrupt initialization, GuC setup, pointer export, and dispatch.
- Key symbols: pointer getters, reset/postinstall hooks, engine/global handlers, and `xe_memirq_guc_sw_int_0_irq_pending()`.
- Dependencies/configuration: used by IRQ setup, LRC programming, and GuC code.
- Integration role: provides the narrow API around the memory-backed interrupt page layout.
- Risks/study notes: header assumes callers already know whether memirq mode is active.
