# Research: sources/bpf-next/arch/x86/include/asm/mmu.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mmu.h`
- Purpose: defines x86 `mm_context_t`, the architecture-specific state stored in `mm_struct`.
- Key symbols/config: flag bits `MM_CONTEXT_*`, fields like `ctx_id`, `tlb_gen`, `next_trim_cpumask`, optional `ldt`, `lam_cr3_mask`, `untag_mask`, `pkey_allocation_map`, `global_asid`, and `INIT_MM_CONTEXT`.
- Dependencies/integration: central to TLB generation tracking, LDT handling, LAM/address tagging, pkeys, VDSO mapping, and global ASID support.
- Risks: `ctx_id` uniqueness and `tlb_gen` monotonicity are core mm/TLB assumptions; optional fields change by config and are consumed by low-level switch code.
- Study notes: pair this with `mmu_context.h`, which populates and consumes the structure.
