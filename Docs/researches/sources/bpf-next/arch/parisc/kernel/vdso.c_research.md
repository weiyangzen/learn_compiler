# Research: sources/bpf-next/arch/parisc/kernel/vdso.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso.c`
- Purpose/integration: Maps the 32-bit or 64-bit vDSO into user processes, tracks its base in `mm->context`, and prepares the page lists for `vm_special_mapping`.
- Key symbols/deps/risks/study notes: `arch_setup_additional_pages()`, `vdso_mremap()`, `vdso_setup_pages()`, `vdso_init()` depend on `vdso{32,64}_{start,end}` blobs, VMA installation helpers, randomization, and compat task detection. Visible risk: on `_install_special_mapping()` failure, `do_munmap()` is called for one page (`PAGE_SIZE`) rather than the full attempted length, which looks suspicious if the chosen area spans more than one page.
