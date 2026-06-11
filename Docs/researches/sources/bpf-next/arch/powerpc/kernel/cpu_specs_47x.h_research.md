# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_47x.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_47x.h`
- Purpose: PVR match table for 47x cores.
- Important symbols: `COMMON_USER_BOOKE`, `cpu_specs[]` entries for 476 variants plus a default generic 47x entry.
- Dependencies: `CPU_FTRS_47X`, `CPU_FTR_476_DD2`, `MMU_FTR_TYPE_47x`, `machine_check_47x`.
- Integration role: advertises 47x-specific cache/MMU/machine-check properties to the generic CPU identification path.
- Risks/study notes: only a few SKUs are distinguished; all use identical platform strings and mostly identical capabilities except the DD2 quirk bit.
