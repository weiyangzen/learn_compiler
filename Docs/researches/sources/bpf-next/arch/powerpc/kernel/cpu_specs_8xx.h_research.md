# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_8xx.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_8xx.h`
- Purpose: single-entry CPU spec table for 8xx processors.
- Important symbols: `cpu_specs[]` with `PVR_8xx`, `CPU_FTRS_8XX`, `MMU_FTR_TYPE_8xx`, `machine_check_8xx`.
- Dependencies: 8xx-only feature/MMU/mcheck definitions.
- Integration role: minimal identification data for this family; there is no per-revision split in the visible file.
- Risks/study notes: comments note possible doze capability but the table does not encode it; any finer differentiation must happen elsewhere.
