# Research: sources/bpf-next/arch/arm/mach-omap2/soc.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/soc.h`
- Purpose: central OMAP/TI/AM/DRA runtime SoC identification header. It defines revision encoding helpers, `soc_is_*`/`cpu_is_*` predicates, feature-bit helpers, and OMAP-scoped initcall wrappers.
- Important symbols: `omap_rev()`, `omap_type()`, macro generators (`IS_OMAP_CLASS`, `IS_AM_SUBCLASS`, etc.), `omap_features`, `OMAP3_HAS_*`, `OMAP4_HAS_PERF_SILICON`, and `omap_*_initcall()` wrappers.
- Dependencies/integration: included across the mach-omap2 tree; predicates are compile-time gated by Kconfig and runtime gated by encoded revision values.
- Risks/study notes: many `soc_is_*` macros default to `0` and are later redefined under config guards, so behavior depends on both build config and runtime revision state. The revision encoding constants at the bottom are effectively part of the platform ABI for feature detection.
