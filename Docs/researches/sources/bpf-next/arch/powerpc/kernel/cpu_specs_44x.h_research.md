# Research: sources/bpf-next/arch/powerpc/kernel/cpu_specs_44x.h

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/cpu_specs_44x.h`
- Purpose: PVR match table for 44x-family CPUs.
- Important symbols/config: `COMMON_USER_BOOKE`, `static struct cpu_spec cpu_specs[] __initdata`, per-entry `pvr_mask/pvr_value`, `cpu_setup`, `machine_check`, `platform`.
- Dependencies: setup functions from `cpu_setup_44x.S`, machine check handlers like `machine_check_440A`, feature macro bundles such as `CPU_FTRS_44X` and `MMU_FTR_TYPE_44x`.
- Integration role: drives early CPU identification and selects the right setup routine/feature set for 440EP/EPx/GRX/GX/SP/SPe/460/APM821xx variants.
- Risks/study notes: several entries use “logical PVR” matching tricks and overlapping masks; manifest order matters because first match wins in `identify_cpu()`.
