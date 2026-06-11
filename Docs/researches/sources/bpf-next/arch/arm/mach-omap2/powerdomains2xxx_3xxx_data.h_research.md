# Research: sources/bpf-next/arch/arm/mach-omap2/powerdomains2xxx_3xxx_data.h

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/powerdomains2xxx_3xxx_data.h`
Purpose: header exposing the shared OMAP2/3 powerdomain objects. Important symbols are just the `extern` declarations for `gfx_omap2_pwrdm` and `wkup_omap2_pwrdm`. Dependencies are limited to `powerdomain.h`; integration role is wiring common domain definitions into family-specific registration files. Risk/study note: declaration-only.
