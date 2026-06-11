# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32-setup.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32-setup.c`
- Purpose and key symbols: kernel-side policy/setup for 32-bit vDSO mapping; manages boot param `vdso32=`, optional `vdso=` alias on 32-bit kernels, global `vdso32_enabled`, and optional sysctl registration.
- Dependencies, integration, risks, study notes: feeds `vma.c`’s `load_vdso32()` path and exposes runtime control under `abi/vsyscall32` or `vm/vdso_enabled`; main risk is that this is policy-only, so callers must still handle disabled mappings.
