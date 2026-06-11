# Research: sources/bpf-next/arch/sparc/kernel/ktlb.S

Source group: `group-000889-2b494475b17c`
Grouped report: `Docs/researches/groups/group-000889-2b494475b17c_research.md`

## `sources/bpf-next/arch/sparc/kernel/ktlb.S`
Purpose: low-level SPARC64 kernel ITLB/DTLB miss handlers for kernel mappings, including sun4u/sun4v patchable fast paths. Important labels are `kvmap_itlb*`, `kvmap_dtlb*`, `kvmap_*_load`, `kvmap_*_longpath`, and the `.sun4v_2insn_patch` sites that runtime patching can rewrite. Dependencies are heavy macro use from `asm/tsb.h` and related headers: `KERN_TSB_LOOKUP_TL1`, `KERN_PGTABLE_WALK`, `TSB_LOCK_TAG`, `TSB_WRITE`, `OBP_TRANS_LOOKUP`, plus hypervisor-specific alternate load branches like `sun4v_itlb_load`. Integration role: this is the hot-path MMU refill/real-fault entry, splitting linear map, vmalloc, OBP, vmemmap, and longpath fault handling. Risk/study notes: the assembly is ABI-sensitive and patch-section-sensitive; study alongside module patching in `module.c` because those `.sun4v_*_patch` sections are consumed later.
