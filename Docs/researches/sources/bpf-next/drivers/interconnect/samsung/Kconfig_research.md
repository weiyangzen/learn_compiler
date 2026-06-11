# Research: sources/bpf-next/drivers/interconnect/samsung/Kconfig

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/interconnect/samsung/Kconfig`
- Purpose: Kconfig entry point for Samsung interconnect drivers.
- Important symbols/configuration: `INTERCONNECT_SAMSUNG` is a top-level bool gated by `ARCH_EXYNOS || COMPILE_TEST`; `INTERCONNECT_EXYNOS` is the actual tristate driver option, defaults to `y` on `ARCH_EXYNOS`, and depends on `INTERCONNECT_SAMSUNG`.
- Dependencies: Kconfig dependency chain only; no code here.
- Integration role: controls whether `drivers/interconnect/samsung/exynos.c` is built and exposed in menuconfig.
- Risks: `INTERCONNECT_EXYNOS` depends indirectly on `INTERCONNECT_SAMSUNG`, so disabling the umbrella option suppresses the concrete driver even on Exynos builds.
- Study notes: the split implies room for future Samsung SoC families under the same menu.
