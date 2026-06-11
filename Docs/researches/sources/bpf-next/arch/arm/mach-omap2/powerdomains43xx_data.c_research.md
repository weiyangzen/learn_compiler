# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomains43xx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomains43xx_data.c`
Purpose: AM43xx powerdomain tables using the OMAP4-style PRCM partitioned model. Important symbols are the AM43xx domain structs, `powerdomains_am43xx`, `am43xx_check_vcvp()` returning 0, and `am43xx_powerdomains_init()` which patches `omap4_pwrdm_operations.pwrdm_has_voltdm` before registration. Dependencies are PRCM43xx/44xx headers and the OMAP4 pwrdm backend. Risk/study note: mutating the global `omap4_pwrdm_operations` function pointer is notable shared-state behavior; it assumes AM43xx init owns that backend customization.
