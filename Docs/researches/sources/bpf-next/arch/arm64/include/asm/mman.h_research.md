# Research: sources/bpf-next/arch/arm64/include/asm/mman.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mman.h`
- Purpose: arch hooks for mmap/mprotect validation and translation of userspace `prot`/mapping flags into arm64 VM flags.
- Key symbols/config: `arch_calc_vm_prot_bits()` enables BTI/MTE/POE-related bits, `arch_calc_vm_flag_bits()` restricts `VM_MTE_ALLOWED` mostly to anonymous/shmem/hugetlb mappings, `arch_validate_prot()` checks supported `PROT_*`, and `arch_validate_flags()` rejects invalid MTE/GCS combinations.
- Integration/risk/study: depends on VFS, hugetlb, shmem, and runtime feature probes; risks are mostly policy regressions when new userspace protection features are added.
