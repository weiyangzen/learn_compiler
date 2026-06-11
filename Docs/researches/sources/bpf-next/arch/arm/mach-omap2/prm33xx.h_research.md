# Research: sources/bpf-next/arch/arm/mach-omap2/prm33xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm33xx.h`
- Purpose: AM33xx PRM base, module offsets, and named register addresses.
- Important symbols: `AM33XX_PRM_BASE`, module offsets like `AM33XX_PRM_DEVICE_MOD`, and key state registers such as `AM33XX_PM_MPU_PWRSTCTRL`.
- Dependencies/integration: consumed by `prm33xx.c` and AM33xx low-level suspend code.
- Risks/study notes: mixes module-offset macros and fully resolved register-address macros; keep the distinction straight when writing C vs assembly.
