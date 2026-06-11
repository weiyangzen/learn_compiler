# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/vdso32.lds.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/vdso32.lds.S`
- Purpose and key symbols: 32-bit vDSO linker/version script; includes the shared layout, sets ELF entry to `__kernel_vsyscall`, and exports `__vdso_*` plus legacy `__kernel_*` syscall/sigreturn symbols under version nodes `LINUX_2.6` and `LINUX_2.5`.
- Dependencies, integration, risks, study notes: symbol-version choices define the userspace ABI surface for 32-bit libc and old binaries; changes here are externally visible even if code stays the same.
