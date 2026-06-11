# Research: sources/bpf-next/arch/x86/include/asm/vdso/vsyscall.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vdso/vsyscall.h`
Purpose: defines x86 vDSO/vclock page layout constants before including the generic vsyscall datapage header. Important symbols: `__VDSO_PAGES`, `VDSO_NR_VCLOCK_PAGES`, `VDSO_VCLOCK_PAGES_START()`, and per-page offsets for pvclock and hvclock. Dependencies: `vdso/datapage.h`, `asm/vgtod.h`, then `asm-generic/vdso/vsyscall.h`. Integration role: pins the memory layout contract between the x86 vDSO image and the kernel-populated timing pages. Risk/study note: include order matters because the generic header depends on the layout macros defined here.
