# Research: sources/bpf-next/arch/powerpc/kernel/vdso.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso.c`
- Purpose: sets up PowerPC vDSO/vvar mappings, tracks the active vDSO base in `mm->context`, applies feature fixups, populates syscall maps, and exposes per-CPU data for `getcpu`.
- Important symbols/config: `arch_setup_additional_pages()`, `vdso32_spec`/`vdso64_spec`, `vdso_fixup_features()`, `vdso_setup_syscall_map()`, `vdso_getcpu_init()`, and `vdso_init()`. It uses embedded blobs `vdso32_start/end` and `vdso64_start/end` and `vm_special_mapping` hooks for mremap/close.
- Integration/risk/study notes: linker-script-generated symbol ranges and datastore layout are ABI for userspace. Mapping alignment, fixup section boundaries, and `mm->context.vdso` lifetime handling are the critical study points.
