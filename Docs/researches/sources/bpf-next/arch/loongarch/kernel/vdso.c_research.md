# Research: sources/bpf-next/arch/loongarch/kernel/vdso.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/vdso.c`
- Sets up LoongArch VDSO mapping metadata and installs VVAR/VDSO pages into new processes.
- `vdso_info` records the embedded image range, special mapping callbacks, and `offset_sigreturn`; `vdso_mremap()` keeps `mm->context.vdso` in sync after remap.
- `init_vdso()` validates alignment, fills per-CPU `vdso_k_arch_data->pdata[cpu].node`, computes image size, and builds the `pages[]` array from PFNs covering `vdso_start..vdso_end`.
- `arch_setup_additional_pages()` allocates a randomized high mapping window, installs VVAR first with `vdso_install_vvar_mapping()`, then the executable `[vdso]` code mapping via `_install_special_mapping()`.
- ABI/study note: `mm->context.vdso` is later used by signal delivery to locate `sigreturn` trampoline code.
