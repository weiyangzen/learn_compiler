# Research: sources/bpf-next/arch/mips/vdso/sigreturn.S

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/vdso/sigreturn.S`
- Purpose/integration: VDSO-provided signal-return trampolines.
- Key symbols/deps: `__vdso_rt_sigreturn` always, `__vdso_sigreturn` only for ABI32, both implemented as direct `syscall` sequences after loading the syscall number.
- Study notes: these are tiny ABI surface symbols that the kernel later locates by offset.
