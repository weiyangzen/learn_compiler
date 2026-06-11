# Research: sources/bpf-next/include/linux/soc/ti/omap1-soc.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/omap1-soc.h`
- Purpose: OMAP1 CPU/revision/class detection macros.
- Important symbols: `omap_rev()`, helpers/macros for revision/class/type extraction, generated `is_omap*()` functions, and `cpu_is_omap*()` macros conditioned on selected SoCs.
- Dependencies/integration: intended for platform code that must discriminate 15xx vs 16xx families and individual SKUs.
- Risks/study notes: preprocessor logic around `MULTI_OMAP1` and `OMAP_NAME` is intricate; behavior changes depending on whether multiple OMAP1 families are built together.
