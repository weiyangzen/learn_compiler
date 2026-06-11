# Research: sources/bpf-next/arch/sparc/vdso/vma.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/vdso/vma.c`
Purpose: runtime vDSO page allocation and userspace mapping setup. Important symbols: `vdso_enabled`, `vdso_mapping64/32`, `init_vdso_image()`, `init_vdso()`, `vdso_addr()`, `map_vdso()`, `arch_setup_additional_pages()`, boot param handler `vdso_setup()`. Dependencies/integration: consumes generated `vdso_image_*_builtin`, allocates real pages, installs special mappings plus VVAR pages, and stores the text base in `mm->context.vdso`. Risks/study notes: if allocation fails vDSO is globally disabled; randomization uses page-table granularity, and mapping must coordinate with `vdso_install_vvar_mapping()`.
