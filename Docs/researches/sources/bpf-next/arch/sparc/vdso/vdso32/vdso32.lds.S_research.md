# Research: sources/bpf-next/arch/sparc/vdso/vdso32/vdso32.lds.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/vdso/vdso32/vdso32.lds.S`
Purpose: 32-bit vDSO linker/version script. Important configuration: defines `BUILD_VDSO32`, includes common layout, and exports both `clock_gettime` and `clock_gettime64` plus `gettimeofday` and their `__vdso_*` aliases. Integration role: establishes compat userspace ABI. Risks/study notes: exported symbol set is intentionally wider than 64-bit because of 32-bit time ABI needs.
