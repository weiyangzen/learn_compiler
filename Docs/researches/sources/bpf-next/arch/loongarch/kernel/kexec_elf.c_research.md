# Research: sources/bpf-next/arch/loongarch/kernel/kexec_elf.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/kexec_elf.c`
Purpose: `kexec_file_load` loader for ELF-format kernels. Important symbols are `_elf_kexec_load`, `elf_kexec_load`, and `kexec_elf_ops`; it walks PT_LOAD headers, adds each as a kexec segment, then loads auxiliary segments and computes `image->start` from ELF entry. Dependencies are generic ELF/kexec helpers, `kexec_build_elf_info`, and `load_other_segments()`. Integration role: alternate file-based loader path for ELF kernels. Risks/study notes: `text_offset` tracks the last PT_LOAD processed, so understanding expected segment order matters when reviewing entry computation and placement behavior.
