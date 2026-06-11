# Research: sources/bpf-next/arch/arm/common/sharpsl_param.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/sharpsl_param.c`
Purpose: Saves manufacturing/bootloader-provided Sharp SL hardware parameter block into a global kernel copy and invalidates fields with bad magic values.

Important symbols/configuration: `PARAM_BASE` differs between `CONFIG_ARCH_SA1100` and others; global `struct sharpsl_param_info sharpsl_param`; `sharpsl_save_param()` checks `COMADJ_MAGIC`, `PHAD_MAGIC`, `UUID_MAGIC`, `TOUCH_MAGIC`, `AD_MAGIC`.

Dependencies/integration: Depends on `asm/mach/sharpsl_param.h` layout and early-memory accessibility.

Risks/study notes: Assumes bootloader-populated parameter area is readable before being overwritten. Invalid fields are set to `-1` sentinels, so consumers must treat them as signed/invalid markers.
