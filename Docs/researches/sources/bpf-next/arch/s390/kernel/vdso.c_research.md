# Research: sources/bpf-next/arch/s390/kernel/vdso.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/vdso.c`
- Runtime setup for the s390 vDSO mapping and page list.
- `map_vdso()` installs VVAR first with `vdso_install_vvar_mapping()`, then the text image as a sealed special mapping; `vdso_mremap()` keeps `mm->context.vdso_base` updated.
- `vdso_addr()` randomizes placement below `VDSO_BASE` when ASLR is enabled. `arch_setup_additional_pages()` is the exec-time entry point.
- `vdso_getcpu_init()` writes the CPU number into the TOD programmable field early so vDSO `getcpu` can be lockless.
- `vdso_apply_alternatives()` applies alternative instruction patches inside the built vDSO ELF before exposing it; `vdso_setup_pages()` turns the embedded blob into a page list.
- Risks/study notes: mapping order and lengths must match the linker script and `VDSO_NR_PAGES`; alternative patching means the vDSO is post-processed machine code, not just linked bytes.
