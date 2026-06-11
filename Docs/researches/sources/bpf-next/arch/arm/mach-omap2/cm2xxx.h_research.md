# Research: sources/bpf-next/arch/arm/mach-omap2/cm2xxx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm2xxx.h`
OMAP2-specific CM register macros layered on top of the shared OMAP2/3 definitions, plus prototypes for the OMAP2 backend helpers. It defines extra register offsets like `OMAP24XX_CM_FCLKEN2` and exports routines for DPLL autoidle, retention checks, and divider programming. Study note: this header is the SoC-specific extension point for older CM layouts, while most raw access primitives live in `cm2xxx_3xxx.h`.
