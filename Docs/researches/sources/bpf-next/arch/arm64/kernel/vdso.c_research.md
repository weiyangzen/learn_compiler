# Research: sources/bpf-next/arch/arm64/kernel/vdso.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso.c`
Purpose: initializes and maps arm64 and optional compat vDSO images plus AArch32 helper pages. Key symbols are `struct vdso_abi_info`, `__vdso_init()`, `__setup_additional_pages()`, `arch_setup_additional_pages()`, and under compat, `aarch32_alloc_kuser_vdso_page()`, `aarch32_alloc_sigpage()`, and `aarch32_setup_additional_pages()`; the code validates ELF magic, builds page lists from embedded images, installs vvar and sealed executable mappings, and tracks `mm->context.vdso`/`sigpage`. Dependencies include the embedded `vdso*_start/end` symbols, `vm_special_mapping`, vvar helpers, `CONFIG_COMPAT_VDSO`, and optional kuser-helper support. Risks: mapping size/layout must stay consistent with `VDSO_NR_PAGES`, compat mappings intentionally differ in writability and fixed-address behavior, and ELF validation is minimal.
