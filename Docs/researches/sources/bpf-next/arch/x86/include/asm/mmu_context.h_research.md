# Research: sources/bpf-next/arch/x86/include/asm/mmu_context.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mmu_context.h`
- Purpose: x86 MM context lifecycle and switch helpers.
- Key symbols/config: `last_mm_ctx_id`, optional `struct ldt_struct`, `init_new_context()`, `destroy_context()`, `switch_mm*()`, `activate_mm`, `deactivate_mm`, LAM helpers (`mm_lam_cr3_mask`, `mm_untag_mask`), pkey duplication, `arch_vma_access_permitted()`, temporary-mm helpers.
- Dependencies/integration: connects mm creation/fork/exit, paravirt hooks, pkeys, LDTs, LAM, global ASIDs, and TLB tracing/switching.
- Risks: this header encodes subtle ordering rules, especially for LAM consistency during `switch_mm_irqs_off()` and for pkey enforcement only on current/non-foreign VMAs.
- Study notes: read `init_new_context()` and LAM comments first; they explain most cross-field invariants from `mmu.h`.
