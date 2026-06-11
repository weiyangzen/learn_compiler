# Research: sources/bpf-next/arch/parisc/kernel/vdso32/vdso32.lds.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/vdso32.lds.S`
- Purpose/integration: Linker script defining the 32-bit vDSO ELF layout, PHDRs, discarded sections, and exported symbol version map.
- Key symbols/deps/risks/study notes: controls text/note/dynamic placement and exports `__vdso_gettimeofday`, `__vdso_clock_gettime`, `__vdso_clock_gettime64`, `__kernel_sigtramp_rt32`, and `__kernel_restart_syscall32`. Visible study point/risk: the export names shown here have `32` suffixes, while the visible assembly sources define unsuffixed `__kernel_sigtramp_rt` and `__kernel_restart_syscall`, so name-aliasing must come from elsewhere or this is inconsistent.
