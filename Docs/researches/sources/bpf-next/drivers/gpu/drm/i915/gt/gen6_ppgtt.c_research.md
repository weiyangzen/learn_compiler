# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_ppgtt.c

Source group: `group-001674-e2fbda1bba57`
Grouped report: `Docs/researches/groups/group-001674-e2fbda1bba57_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_ppgtt.c`
Purpose: implementation of gen6-style PPGTT page-table management, including PDE writes in GGTT space, scratch setup, VA allocation, PTE insertion/clearing, PD binding, pinning, and teardown.
Key symbols: `gen6_write_pde`, `gen6_ppgtt_clear_range`, `gen6_ppgtt_insert_entries`, `gen6_flush_pd`, `gen6_alloc_va_range`, `gen6_ppgtt_init_scratch`, `gen6_ppgtt_pin/unpin`, `gen6_ppgtt_create`.
Dependencies/integration: depends on generic VM/PT allocators, GGTT scratch space, runtime PM during PD flush, VMA ops override (`pd_vma_ops`) for PD object binding, and generation-specific PTE/PDE encodings.
Risks/study notes: comments call out an important hardware limitation: PDEs cannot be removed live, only PTEs reset to scratch; `scan_for_unused_pt` defers PT freeing until PD unbind; PD is represented by a dummy internal GEM object whose VMA in GGTT anchors the hardware-visible PDE array.
