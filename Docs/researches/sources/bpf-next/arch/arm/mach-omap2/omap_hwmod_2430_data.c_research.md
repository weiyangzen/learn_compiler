# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2430_data.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2430_data.c`
- Purpose: OMAP2430-specific module catalog and interconnect registration, similar to the 2420 file but with 2430-only peripherals and revised class metadata.
- Important symbols: `omap2430_usbhsotg_hwmod` with `usbotg_class`, `omap2430_mmc{1,2}_hwmod`, `omap2430_mcspi3_hwmod`, `omap2430_gpio5_hwmod`; OCP link table `omap2430_hwmod_ocp_ifs[]`.
- Dependencies: common OMAP2 data plus `soc.h` for runtime chip checks, HSMMC/I2C platform-data headers, and register macros from 24xx CM/PRM headers.
- Integration role: binds 2430-specific PRCM offsets, sysconfig layouts, and special peripheral policies into the shared hwmod framework.
- Risks: USB OTG explicitly opts out of generic smart-idle/standby (`HWMOD_NO_OCP_AUTOIDLE | HWMOD_SWSUP_SIDLE | HWMOD_SWSUP_MSTANDBY`) because of silicon errata; MMC and GPIO rely on `HWMOD_CONTROL_OPT_CLKS_IN_RESET`, so reset correctness depends on optional clock metadata being right.
- Study notes: unlike 2420, this file introduces more class-local `sysc` descriptions with idlemodes encoded up front. It is a good example of how hwmod data captures errata workarounds declaratively.
