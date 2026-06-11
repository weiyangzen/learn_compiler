# Research: sources/bpf-next/arch/sparc/include/asm/mman.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/mman.h`
- Purpose: SPARC-specific `mmap`/protection validation hooks, with sparc64 ADI support.
- Key symbols/config: `arch_mmap_check`, `sparc_mmap_check()`, and on sparc64 `arch_calc_vm_prot_bits`, `arch_validate_prot`, `arch_validate_flags`, `ipi_set_tstate_mcde()`, and `VM_SPARC_ADI` enablement logic.
- Dependencies/integration: tied into generic mmap/prot handling; depends on `adi_64.h`, `pt_regs`, and `mm_cpumask`.
- Risks/study notes: enabling `PROT_ADI` mutates current registers, mm context, and broadcasts IPIs. ADI is rejected for `VM_PFNMAP`, `VM_MIXEDMAP`, and mergeable VMAs.
