# Research: sources/bpf-next/arch/arm/mach-omap2/cm3xxx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm3xxx.h`
OMAP3-specific CM register definitions and prototypes for the OMAP3 backend/context routines. It extends the shared OMAP2/3 CM header with OMAP3-only offsets like `OMAP3430_CM_SLEEPDEP`, `OMAP3430_CM_CLKEN_PLL`, and `OMAP3_CM_CLKOUT_CTRL_OFFSET`. Study note: some symbolic aliases reuse generic register slots for different meanings (`CM_CLKSEL2` as `CM_SLEEPDEP`), which explains why backend code is tightly SoC-specific.
