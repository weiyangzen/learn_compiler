# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_migrate.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_migrate.c`
- Purpose: builds a pinned migration VM/context on copy engines and emits GPU-side PTE rewrite plus blit command streams for memory copy/clear, including Flat CCS handling.
- Important symbols/configuration: `CHUNK_SZ`, `migrate_vm()`, `pinned_context()`, `emit_no_arbitration()`, `emit_pte()`, `emit_copy()`, `emit_copy_ccs()`, `intel_context_migrate_copy()`, `intel_context_migrate_clear()`. 64K-page platforms use a special three-window VM layout and compact PT/PDE toggling.
- Dependencies/integration: depends on copy-engine BLT support, `i915_ppgtt_create`, VM PT stash APIs, PAT index selection, request/ring emission, scatterlist DMA iteration, engine flush hooks, Flat CCS platform macros, and migration context pinning.
- Risks/study notes: correctness relies on non-preemptible request windows because PTE rewrites and BLTs share fixed virtual ranges. CCS sideband copy logic is subtle, especially mixed lmem/smem paths and “overwrite old CCS to avoid leakage” behavior.
