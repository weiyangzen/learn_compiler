# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_regs.h

Source group: `group-001703-b02815f48ded`
Grouped report: `Docs/researches/groups/group-001703-b02815f48ded_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_regs.h`
Purpose: central register/bitfield catalog for Lima PMU, L2 cache, GP, PP, MMU, VM page-table flags, DLBU, and broadcast blocks. Key symbols are the IRQ mask aggregates (`LIMA_GP_IRQ_MASK_*`, `LIMA_PP_IRQ_MASK_*`) and VM flag bundles (`LIMA_VM_FLAGS_CACHE`, `LIMA_VM_FLAGS_UNCACHE`), which other code can reuse instead of hard-coding bit mixes. Integration/risk: this is ABI-like hardware metadata shared by low-level MMIO code; correctness depends on matching the right Mali variant, and minor naming oddities such as `LIMA_L2_CACHE_ERFCNT_VAL1` deserve cross-checking when used.
