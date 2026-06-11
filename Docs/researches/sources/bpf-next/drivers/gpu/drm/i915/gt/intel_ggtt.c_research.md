# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt.c

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt.c`
- Purpose: implementation of GGTT probing, initialization, suspend/resume, PTE encode/decode, VMA bind/unbind, platform-specific invalidate paths, optional bind-context-based GGTT updates, aliasing PPGTT setup, and resource reservation.
- Important symbols/configuration: `i915_ggtt_init_hw()`, `i915_ggtt_suspend_vm()`, `i915_ggtt_resume_vm()`, `intel_ggtt_bind_vma()`, `intel_ggtt_unbind_vma()`, per-gen PTE helpers (`gen8_ggtt_pte_encode`, `mtl_ggtt_pte_encode`, `gen6_*`), and probe/setup functions (`gen8_gmch_probe`, `gen6_gmch_probe`, `ggtt_probe_hw`, `init_ggtt`).
- Key behaviors: newer platforms optionally update GGTT via a BCS0 bind context (`gen8_ggtt_bind_ptes`) when `intel_gt_is_bind_context_ready()`, otherwise they fall back to CPU/MMIO writes. Invalidate behavior varies between plain GGTT flushes and GuC-assisted TLB invalidation (`guc_ggtt_invalidate`).
- Address-space management: reserves error-capture space and a top GGTT region for GuC firmware, clears holes to scratch, enforces a final guard page, supports aliasing PPGTT on `INTEL_PPGTT_ALIASING`, and rewires bind/unbind ops accordingly.
- Dependencies: DRM MM and GEM VMA/object infrastructure, GT PM/engine context/request machinery, scatterlist iterators, runtime PM, Intel uncore MMIO, GuC/uc interfaces, and multiple platform feature macros.
- Integration role: this file is the core GGTT VM implementation used by GEM/GT code for global mappings, BAR aperture visibility, firmware placement, suspend/resume restoration, and some error-capture/reset paths.
- Risks: platform branching is dense and correctness depends on choosing the right PTE format, invalidate path, and mapping method. Binder-based updates add request/PM dependencies to what is otherwise a page-table write path; failures intentionally fall back, so behavior can vary at runtime.
- Study notes: separate the file mentally into four areas: init/probe, PTE update primitives, suspend/resume, and aliasing/bind-context extras. The bind path is worth tracing because it crosses memory-management and engine-submission layers.
