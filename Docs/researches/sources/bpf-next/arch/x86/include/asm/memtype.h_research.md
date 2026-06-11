# Research: sources/bpf-next/arch/x86/include/asm/memtype.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/memtype.h`
- Purpose: PAT/memory-type reservation API for x86.
- Key symbols/config: `pat_enabled`, `pat_bp_init`, `pat_cpu_init`, `memtype_reserve/free`, `memtype_kernel_map_sync`, `memtype_reserve_io/free_io`, `pat_pfn_immune_to_uc_mtrr`, `x86_has_pat_wp`, `pgprot2cachemode`.
- Dependencies/integration: bridges page-cache-mode logic, PAT initialization, IO memory reservations, and MTRR interactions.
- Risks: callers must keep start/end ranges and returned cache modes consistent; wrong use can create conflicting cacheability attributes.
- Study notes: this header exposes interfaces only; actual policy lives elsewhere.
