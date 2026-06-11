# Research: sources/bpf-next/arch/csky/kernel/vdso/vdso.lds.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vdso/vdso.lds.S`
Custom linker script for the vDSO. It fixes segment layout, places text at offset `0x800`, defines PT_LOAD/PT_DYNAMIC/PT_NOTE/PT_GNU_EH_FRAME headers, and exports only `__vdso_rt_sigreturn` under version `LINUX_5.10`. This is central ABI surface for the user-mapped ELF.
