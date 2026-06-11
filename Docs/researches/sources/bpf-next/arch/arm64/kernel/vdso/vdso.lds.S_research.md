# Research: sources/bpf-next/arch/arm64/kernel/vdso/vdso.lds.S

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso/vdso.lds.S`
Purpose: linker script for the 64-bit vDSO shared object. It defines a single RX PT_LOAD plus PT_DYNAMIC/PT_NOTE, exports vvar symbols, orders text/altinstructions/dynamic/rela/rodata, discards `.note.gnu.property`, `.eh_frame`, `.data`, and `.bss`, and version-exports only the supported vDSO entry points plus `VDSO_sigtramp`. Dependencies are `asm/vdso.h`, `asm/vdso/vsyscall.h`, `vdso/datapage.h`, and generic linker macros. Risks: section order, segment flags, and exported symbol/version set are all ABI-critical.
