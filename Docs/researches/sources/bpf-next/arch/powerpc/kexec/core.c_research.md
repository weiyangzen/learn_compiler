# Research: sources/bpf-next/arch/powerpc/kexec/core.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kexec/core.c`
- Purpose: common PowerPC kexec/crash-kernel control path, including crash shutdown, transition into new kernels, crashkernel reservation, and device-tree export of kexec metadata.
- Important symbols/config: `machine_kexec()` disables local ftrace around `ppc_md.machine_kexec`/`default_machine_kexec`, `arch_reserve_crashkernel()`, `kdump_cma_reserve()`, `overlaps_crashkernel()`, and late `kexec_setup()` populating `/chosen` properties such as `linux,kernel-end` and crashkernel base/size.
- Integration/risk/study notes: depends on memblock, OF tree mutation, firmware features, and global linker symbols like `_stext/_end`. Reservation logic is config- and platform-sensitive, especially non-static kernels and pseries/LPAR crash-base placement.
