# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_cs.c

Source group: `group-001675-41816f7b3cd4`
Grouped report: `Docs/researches/groups/group-001675-41816f7b3cd4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_cs.c`
- Purpose: initializes engine objects, determines engine masks and MMIO bases, sets defaults/capabilities, manages status pages, breadcrumbs, sched engines, pinned kernel contexts, TLB invalidation info, idle/stop logic, register dumps, and common engine lifecycle.
- Important symbols: `intel_engines_init_mmio()`, `intel_engines_init()`, `intel_engine_setup()`, `intel_engine_context_size()`, `engine_setup_common()`, `engine_init_common()`, `init_status_page()`, `intel_engine_init_tlb_invalidation()`, `intel_engine_stop_cs()`, `intel_engine_is_idle()`, `intel_engine_dump()`.
- Dependencies: almost every GT subsystem: uncore/MMIO, request/scheduler, breadcrumbs, contexts, execlists or GuC submission, GT PM, workarounds, media/compute fuse handling, status-page GEM/VMA setup.
- Integration role: central assembly point for physical engine objects and their common runtime behavior, independent of the chosen submission backend.
- Risks: broad platform matrix with many per-generation tables and fuse rules; incorrect engine-mask or MMIO-base decisions would corrupt the whole engine topology; stop/reset/idle logic must operate safely during failure recovery.
- Study notes: start from `intel_engines_init_mmio()` and `intel_engines_init()`; they show the separation between discovering engines, creating engine objects, and attaching backend-specific submission.
