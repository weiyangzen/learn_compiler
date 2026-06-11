# Research: sources/bpf-next/arch/sparc/vdso/vdso.lds.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/vdso/vdso.lds.S`
Purpose: 64-bit vDSO top-level linker/version script. Important configuration: defines `BUILD_VDSO64`, includes common layout, and exports only `clock_gettime`, `__vdso_clock_gettime`, `gettimeofday`, and `__vdso_gettimeofday` under `LINUX_2.6`. Integration role: controls final 64-bit vDSO ABI surface. Risk/study note: symbol versioning is explicit and minimal.
