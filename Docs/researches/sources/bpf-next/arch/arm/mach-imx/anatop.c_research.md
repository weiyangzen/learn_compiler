# Research: sources/bpf-next/arch/arm/mach-imx/anatop.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/anatop.c`
- Purpose: ANATOP analog block support for suspend preparation and SoC revision detection.
- Important symbols: `imx_anatop_pre_suspend()/post_resume()`, `imx_init_revision_from_anatop()`, `imx_anatop_init()`, voltage-control bit macros, `anatop` regmap.
- Dependencies/integration/risk: depends on ANATOP and SRC DT/syscon nodes plus DDR-type query from MMDC; revision decoding has SoC-specific register offsets and special handling for i.MX6ULZ detection.
