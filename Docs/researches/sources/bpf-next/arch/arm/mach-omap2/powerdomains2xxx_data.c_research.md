# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomains2xxx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomains2xxx_data.c`
Purpose: OMAP24xx-specific powerdomain definitions and init routines. Important symbols are the per-domain structs (`dsp_pwrdm`, `mpu_24xx_pwrdm`, `core_24xx_pwrdm`, `mdm_pwrdm`), the registration arrays `powerdomains_omap24xx` / `powerdomains_omap2430`, and init entry points `omap242x_powerdomains_init()` / `omap243x_powerdomains_init()`. Dependencies are common 2xxx/3xxx powerdomain data plus the OMAP2 pwrdm backend. Risk/study note: registration is CPU-ID gated, so shared data is reused but only conditionally added; `mdm_pwrdm` is 2430-only.
