# Research: sources/bpf-next/arch/powerpc/include/asm/vdso.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/vdso.h`
Purpose: top-level PowerPC vDSO constants, generated offset inclusion, and small assembler helper macros for 32/64-bit vDSO functions. Dependencies/integration: depends on generated `vdso{32,64}-offsets.h` and separate VDSO32/VDSO64 builds; risk/study note: symbol-offset macros are part of the kernel-to-user vDSO ABI surface.
