# Research: sources/bpf-next/arch/x86/entry/vdso/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/Makefile`
- Purpose and key symbols: top-level build wiring for x86 vDSO pieces; always builds kernel-side `vma.o` and `extable.o`, conditionally `vdso32-setup.o`, plus architecture-specific `vdso64/` and `vdso32/` subdirs.
- Dependencies, integration, risks, study notes: this is the directory-level composition point for user-mapped vDSO images and their kernel-side mapping logic; config gates (`CONFIG_X86_64`, `CONFIG_COMPAT_32`) decide which ABIs are produced.
